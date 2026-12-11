#########################################################################################
# SCENARIO 15 - 1: Data mover repository password (Kopia / Restic)
#########################################################################################

By default, when Trident Protect backs up volume data to an AppVault using **Kopia** or **Restic**, the data mover repository is encrypted with a built-in default password.  
You can override it by providing your own Kubernetes Secret containing `KOPIA_PASSWORD` and/or `RESTIC_PASSWORD`, and referencing it in the AppVault (`spec.dataMoverPasswordSecretRef`).

This chapter follows the procedure documented in [Use Trident Protect AppVault objects to manage buckets](https://docs.netapp.com/us-en/trident/trident-protect/trident-protect-appvault-custom-resources.html).  
You are going to:  
- create a data mover password secret & an AppVault that references it  
- deploy Busybox, write data, define the application & create a backup  
- check what is stored in the bucket  
- restore the backup to a new namespace  

A few things to know before starting:  
- You only need to include the key for the data mover you use (`KOPIA_PASSWORD` for Kopia, `RESTIC_PASSWORD` for Restic). Kopia is the default data mover.  
- This method encrypts the **volume data** in the Kopia/Restic repositories, **not** the application metadata (`application.json`, Kubernetes Secrets, etc.). To encrypt metadata and rotate passwords, use `spec.vaultPasswordSecretRef` (see [chapter 2](../2_Metadata_Encryption/)).  
- Keep the password in a safe place. If the cluster or the `trident-protect` namespace is deleted, you will need this exact password to restore your backups.  
- `spec.dataMoverPasswordSecretRef` is kept for backward compatibility. For new AppVaults, NetApp recommends using `spec.vaultPasswordSecretRef`.  

## A. Data mover secret & AppVault

First, create the secret containing the custom data mover password(s) in the `trident-protect` namespace:  
```bash
kubectl -n trident-protect create secret generic data-mover-secret \
  --from-literal=KOPIA_PASSWORD='LoD-Kopia-Pass-1' \
  --from-literal=RESTIC_PASSWORD='LoD-Restic-Pass-1'
```
> Only include the parameter(s) for the data mover(s) you plan to use. If you only use **Kopia** (the default data mover), you don't need the `RESTIC_PASSWORD` parameter, and the secret can be created with the Kopia password alone:  
> ```bash
> kubectl -n trident-protect create secret generic data-mover-secret \
>   --from-literal=KOPIA_PASSWORD='LoD-Kopia-Pass-1'
> ```
We also need a secret with the bucket keys. The second bucket belongs to another SVM, hence has its own keys:  
```bash
BUCKETKEY=$(grep "access_key" /root/ansible_S3_SVM2_result.txt | cut -d ":" -f 2 | cut -b 2- | sed 's/..$//') && echo $BUCKETKEY
BUCKETSECRET=$(grep "secret_key" /root/ansible_S3_SVM2_result.txt | cut -d ":" -f 2 | cut -b 2- | sed 's/..$//') && echo $BUCKETSECRET

kubectl create secret generic -n trident-protect s3-2-creds \
  --from-literal=accessKeyID=$BUCKETKEY \
  --from-literal=secretAccessKey=$BUCKETSECRET
```
> If you already created _s3-2-creds_ in this namespace (e.g. in Scenario10 or chapter 2), the command returns an _AlreadyExists_ error, which is fine.

The data mover secret is referenced with the `--data-mover-password-secret-ref` flag of `tridentctl-protect create appvault`, which sets `spec.dataMoverPasswordSecretRef` in the AppVault:  
```bash
$ tridentctl-protect create appvault OntapS3 dm-encrypted-vault \
  -s s3-2-creds \
  --bucket s3lod2 \
  --endpoint 192.168.0.231 \
  --skip-cert-validation \
  --no-tls \
  --data-mover-password-secret-ref data-mover-secret \
  -n trident-protect
Flag --data-mover-password-secret-ref has been deprecated, use --vault-password-secret-ref instead
AppVault "dm-encrypted-vault" created.
```
You can verify with `--dry-run` that `spec.dataMoverPasswordSecretRef` is set, and check that the AppVault is `Available`:  
```bash
$ tridentctl-protect create appvault OntapS3 dm-encrypted-vault -s s3-2-creds --bucket s3lod2 --endpoint 192.168.0.231 --skip-cert-validation --no-tls --data-mover-password-secret-ref data-mover-secret -n trident-protect --dry-run | grep dataMoverPasswordSecretRef
  dataMoverPasswordSecretRef: data-mover-secret

$ tridentctl-protect get appvault dm-encrypted-vault -n trident-protect
+--------------------+----------+-----------+-------+---------+-----+
|        NAME        | PROVIDER |   STATE   | ERROR | MESSAGE | AGE |
+--------------------+----------+-----------+-------+---------+-----+
| dm-encrypted-vault | OntapS3  | Available |       |         | 12s |
+--------------------+----------+-----------+-------+---------+-----+
```

## B. Deploy Busybox & write data

The manifest creates the namespace `tpsc15dm`, a secret (_app-credentials_), a PVC and a Busybox deployment:  
```bash
$ kubectl create -f busybox.yaml
namespace/tpsc15dm created
secret/app-credentials created
persistentvolumeclaim/mydata created
deployment.apps/busybox created

$ kubectl get -n tpsc15dm pod,pvc,secret
NAME                          READY   STATUS    RESTARTS   AGE
pod/busybox-7f96d99bc-abc12   1/1     Running   0          35s

NAME                           STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS        VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/mydata   Bound    pvc-202f439d-1a29-4c77-a0d2-403c2942fdab   1Gi        RWX            storage-class-nfs   <unset>                 35s

NAME                     TYPE     DATA   AGE
secret/app-credentials   Opaque   1      35s
```
Let's write some data into the volume:  
```bash
$ kubectl exec -n tpsc15dm $(kubectl get pod -n tpsc15dm -o name) -- sh -c 'echo "bbox data-mover encryption test" > /data/file.txt'
$ kubectl exec -n tpsc15dm $(kubectl get pod -n tpsc15dm -o name) -- more /data/file.txt
bbox data-mover encryption test
```

## C. Define the application & create a backup

Define the application for the namespace:  
```bash
$ tridentctl-protect create app bboxdm --namespaces tpsc15dm -n tpsc15dm
Application "bboxdm" created.

$ tridentctl-protect get app -n tpsc15dm
+--------+------------+-------+-----+
|  NAME  | NAMESPACES | STATE | AGE |
+--------+------------+-------+-----+
| bboxdm | tpsc15dm   | Ready | 10s |
+--------+------------+-------+-----+
```
Create a backup using the `dm-encrypted-vault` AppVault and the Kopia data mover:  
```bash
$ tridentctl-protect create backup bboxdmbkp1 --app bboxdm --appvault dm-encrypted-vault --data-mover kopia -n tpsc15dm
Backup "bboxdmbkp1" created.

$ tridentctl-protect get backup -n tpsc15dm
+------------+--------+----------------+-----------+-------+-------+
|    NAME    |  APP   | RECLAIM POLICY |   STATE   | ERROR |  AGE  |
+------------+--------+----------------+-----------+-------+-------+
| bboxdmbkp1 | bboxdm | Retain         | Completed |       | 1m20s |
+------------+--------+----------------+-----------+-------+-------+
```
Wait for the state `Completed` before continuing.  

If you have the _aws_ CLI configured with the _s3lod2_ profile, you can inspect the bucket:  
```bash
$ BKPPATH=$(kubectl get backup bboxdmbkp1 -n tpsc15dm -o jsonpath='{.status.appArchivePath}') && echo $BKPPATH
bboxdm_<application-uid>/backups/bboxdmbkp1_<backup-uid>

$ aws s3 cp --profile s3lod2 --no-verify-ssl --endpoint-url http://192.168.0.231 s3://s3lod2/$BKPPATH/application.json - | file -
/dev/stdin: JSON data
```
Notice the difference with [chapter 2](../2_Metadata_Encryption/):  
- The Kopia repository under `kopia/` is encrypted with your custom `KOPIA_PASSWORD`.  
- The application metadata (`application.json`, `resource_backup.tar.gz`, etc.) is **still plain JSON** (unless `resourceBackupEncryptionEnabled` was already enabled globally in Trident Protect).  

## D. Restore to a new namespace

Let's restore the backup into a new namespace to verify that Trident Protect decrypts the Kopia repository transparently using `data-mover-secret`:  
```bash
$ kubectl create ns tpsc15dmbr1
namespace/tpsc15dmbr1 created

$ BKPPATH=$(tridentctl-protect get appvaultcontent dm-encrypted-vault --app bboxdm --show-resources backup --show-paths -n trident-protect | grep bboxdmbkp1 | awk -F '|' '{gsub(/ /,"",$(NF-1)); print $(NF-1)}') && echo $BKPPATH

$ tridentctl-protect create br bboxdmbr1 -n tpsc15dmbr1 \
  --namespace-mapping tpsc15dm:tpsc15dmbr1 \
  --appvault dm-encrypted-vault \
  --path $BKPPATH
BackupRestore "bboxdmbr1" created.

$ tridentctl-protect get br -n tpsc15dmbr1
+-----------+--------------------+-----------+-------+-----+
|   NAME    |      APPVAULT      |   STATE   | ERROR | AGE |
+-----------+--------------------+-----------+-------+-----+
| bboxdmbr1 | dm-encrypted-vault | Completed |       | 48s |
+-----------+--------------------+-----------+-------+-----+
```
Check the restored data & secret:  
```bash
$ kubectl exec -n tpsc15dmbr1 $(kubectl get pod -n tpsc15dmbr1 -o name) -- more /data/file.txt
bbox data-mover encryption test

$ kubectl get secret app-credentials -n tpsc15dmbr1 -o jsonpath='{.data.dbpassword}' | base64 -d; echo
S3cr3t-App-Passw0rd
```

## E. Migrating to `vaultPasswordSecretRef`

If you have an existing AppVault using `spec.dataMoverPasswordSecretRef` and want to move to `spec.vaultPasswordSecretRef` (to also encrypt metadata and enable password rotation):  
1. Keep `spec.dataMoverPasswordSecretRef` and its Secret (`data-mover-secret`) in place.  
2. Rotate the password to a new `VAULT_PASSWORD` Secret using `spec.vaultPasswordSecretRef` (follow [chapter 2](../2_Metadata_Encryption/)).  
3. Once rotation finishes, remove `spec.dataMoverPasswordSecretRef` from the AppVault and delete the old `data-mover-secret` if nothing else uses it.  

## F. Cleanup (optional)

```bash
kubectl delete ns tpsc15dm tpsc15dmbr1
```
Backups have the _Retain_ reclaim policy, so their content stays in the bucket after the namespaces are gone.  
Do not delete `data-mover-secret` if you plan to restore these backups later.  
