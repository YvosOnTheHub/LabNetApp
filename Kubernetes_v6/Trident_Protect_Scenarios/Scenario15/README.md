#########################################################################################
# SCENARIO 15: AppVault encryption & vault password rotation
#########################################################################################

By default, the metadata Trident Protect writes in an AppVault (application definition, Kubernetes resources, **including Secrets**) is stored without encryption.  
Trident Protect can encrypt it. The encryption key is itself protected by a **vault password**, that you can rotate without rewriting the data already stored in the bucket.

This scenario follows the procedure documented in [Encrypt AppVault metadata for Trident Protect snapshots and backups](https://docs.netapp.com/us-en/trident/trident-protect/trident-protect-encrypt-appvault-metadata.html).  
You are going to:  
- enable metadata encryption in Trident Protect  
- create a vault password (a secret) & an AppVault that uses it  
- deploy Busybox, write data, define the application & create a first backup  
- restore this backup to a new namespace to check that everything works  
- rotate the vault password & monitor the operation  
- create a second backup  
- restore both backups to 2 different namespaces  

A few things to know before starting:  
- Encryption is **disabled** by default. It is enabled for the whole Trident Protect installation with a Helm value (`resourceBackupEncryptionEnabled`).  
- If an AppVault has no `spec.vaultPasswordSecretRef`, Trident Protect uses an **insecure default password**. Always set your own, one per AppVault.  
- Setting the password when the AppVault is created (before any data is stored) takes effect immediately. For an AppVault that already holds data, you need to **rotate** the password.  
- Changing the password does **not** rewrite the encrypted data. The key is simply protected with the new password. Data stored before the change remains readable, and so does data stored before encryption was enabled.  
- One rotation moves **every Kopia & Restic repository** found in the AppVault (bucket + prefix) to the new password. This is why this scenario uses a dedicated bucket.  

Prerequisites, already covered by the previous scenarios:  
- Trident and Trident Protect on the primary Kubernetes cluster ([Scenario01](../Scenario01/) & [Scenario02](../Scenario02/)).  
- The storage class `storage-class-nfs` & a VolumeSnapshotClass.  
- The _tridentctl-protect_ CLI.  
- The _aws_ CLI configured to browse the bucket ([Scenario03](../Scenario03/)), which is optional but useful here.  
- A **dedicated bucket**: the second bucket _s3lod2_ (SVM _svm_s3_2_) created in [Scenario10](../Scenario10/). The bucket keys are in */root/ansible_S3_SVM2_result.txt*. If you do not have it yet, follow the first chapter of Scenario10 (_Second Bucket Creation_).  

> If you ran the second part of Scenario10, the bucket _s3lod2_ is the destination of a SnapMirror relationship and is read-only. Delete the relationship (_scenario10_snapmirror_delete.yaml_) before going any further. Also, any Trident Protect data left in that bucket will be moved to the new password by the rotation. Starting with an empty bucket gives the cleanest result.

Everything runs on the primary host (_RHEL3_), on a single Kubernetes cluster.

If you have not yet read the [Addenda08](../../Addendum/Addenda08) about the Docker Hub management, it would be a good time to do so.  
The shell script *scenario15_pull_images.sh* pulls the Busybox image used here and pushes it to the local private registry:  
```bash
sh scenario15_pull_images.sh
```

## A. Enable metadata encryption

The feature is enabled with the Helm value `resourceBackupEncryptionEnabled`.  
`--reuse-values` keeps the parameters used during the installation (private registry, cluster name, ...), and we stay on the chart version installed in Scenario02:  
```bash
helm upgrade trident-protect netapp-trident-protect/trident-protect \
  --version 100.2610.0 \
  --namespace trident-protect \
  --reuse-values \
  --set resourceBackupEncryptionEnabled=true \
  --force-conflicts

kubectl -n trident-protect rollout restart deploy/trident-protect-controller-manager
```
Let's check that the value is set & that Trident Protect is running:  
```bash
$ helm get values trident-protect -n trident-protect | grep -i encryption
resourceBackupEncryptionEnabled: true

$ kubectl get -n trident-protect po
NAME                                                  READY   STATUS    RESTARTS   AGE
trident-protect-controller-manager-6d7c9f5b8c-x2k9q   1/1     Running   0          25s
```
From now on, new snapshot & backup metadata is encrypted before being stored in an AppVault.  

>> For the time being, you need to restart the pod so that it picks up the new configuration.  
>> Not restarting it implies that the metadata would not get encrypted.  

## B. Vault password & AppVault

Let's first create the secret that contains the vault password. It must:  
- be in the same namespace as the AppVault  
- contain a key named **VAULT_PASSWORD**  
- not be empty, nor contain a line break, nor start or end with a blank character  
```bash
kubectl -n trident-protect create secret generic vault-password \
  --from-literal=VAULT_PASSWORD='LoD-Vault-Pass-1'
```
We also need a secret with the bucket keys. The second bucket belongs to another SVM, hence has its own keys:  
```bash
BUCKETKEY=$(grep "access_key" /root/ansible_S3_SVM2_result.txt | cut -d ":" -f 2 | cut -b 2- | sed 's/..$//') && echo $BUCKETKEY
BUCKETSECRET=$(grep "secret_key" /root/ansible_S3_SVM2_result.txt | cut -d ":" -f 2 | cut -b 2- | sed 's/..$//') && echo $BUCKETSECRET

kubectl create secret generic -n trident-protect s3-2-creds \
  --from-literal=accessKeyID=$BUCKETKEY \
  --from-literal=secretAccessKey=$BUCKETSECRET
```
> If you already created _s3-2-creds_ in this namespace with Scenario10, the command returns an _AlreadyExists_ error, which is fine.

The password secret is referenced with the `--vault-password-secret-ref` flag of `tridentctl-protect create appvault`, which sets `spec.vaultPasswordSecretRef` in the AppVault.  
The other parameters are the same as in Scenario03 (_--no-tls_ and _--skip-cert-validation_), with the keys of the second bucket:  
```bash
$ tridentctl-protect create appvault OntapS3 encrypted-vault \
  -s s3-2-creds \
  --bucket s3lod2 \
  --endpoint 192.168.0.231 \
  --skip-cert-validation \
  --no-tls \
  --vault-password-secret-ref vault-password \
  -n trident-protect
AppVault "encrypted-vault" created.
```
The `--dry-run` flag prints the AppVault manifest instead of creating it. It is a quick way to check that `spec.vaultPasswordSecretRef` is set:  
```bash
$ tridentctl-protect create appvault OntapS3 encrypted-vault -s s3-2-creds --bucket s3lod2 --endpoint 192.168.0.231 --skip-cert-validation --no-tls --vault-password-secret-ref vault-password -n trident-protect --dry-run | grep vaultPasswordSecretRef
  vaultPasswordSecretRef: vault-password
```
```bash
$ tridentctl-protect get appvault encrypted-vault -n trident-protect
+-----------------+----------+-----------+-------+---------+-----+
|      NAME       | PROVIDER |   STATE   | ERROR | MESSAGE | AGE |
+-----------------+----------+-----------+-------+---------+-----+
| encrypted-vault | OntapS3  | Available |       |         | 12s |
+-----------------+----------+-----------+-------+---------+-----+
```
The AppVault status tells which password secret is currently protecting the key. Keep this command handy, it is used again during the rotation:  
```bash
$ kubectl get appvault encrypted-vault -n trident-protect -o jsonpath='{"current : "}{.status.repositoryPasswordSecretRef}{"\nprevious: "}{.status.previousRepositoryPasswordSecretRef}{"\nrotation: "}{.status.vaultPasswordRotation}{"\n"}'
current : vault-password
previous:
rotation:
```

## C. Deploy Busybox & write data

The manifest creates the namespace, a secret (_app-credentials_), a PVC and a Busybox deployment.  
The secret is there on purpose: it is the kind of sensitive object that ends up in the application metadata stored in the AppVault.  
```bash
$ kubectl create -f busybox.yaml
namespace/tpsc15busybox created
secret/app-credentials created
persistentvolumeclaim/mydata created
deployment.apps/busybox created

$ kubectl get -n tpsc15busybox pod,pvc,secret
NAME                          READY   STATUS    RESTARTS   AGE
pod/busybox-7f96d99bc-hj6z9   1/1     Running   0          48s

NAME                           STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS        VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/mydata   Bound    pvc-101f439d-1a29-4c77-a0d2-403c2942fdab   1Gi        RWX            storage-class-nfs   <unset>                 48s

NAME                     TYPE     DATA   AGE
secret/app-credentials   Opaque   1      48s
```
Let's write the first line of data:  
```bash
$ kubectl exec -n tpsc15busybox $(kubectl get pod -n tpsc15busybox -o name) -- sh -c 'echo "bbox test1 - written BEFORE the password rotation" > /data/file.txt'
$ kubectl exec -n tpsc15busybox $(kubectl get pod -n tpsc15busybox -o name) -- more /data/file.txt
bbox test1 - written BEFORE the password rotation
```

## D. Define the application & create the first backup

The application is the whole namespace:  
```bash
$ tridentctl-protect create app bbox --namespaces tpsc15busybox -n tpsc15busybox
Application "bbox" created.

$ tridentctl-protect get app -n tpsc15busybox
+------+---------------+-------+-----+
| NAME |  NAMESPACES   | STATE | AGE |
+------+---------------+-------+-----+
| bbox | tpsc15busybox | Ready | 13s |
+------+---------------+-------+-----+
```
Now the backup, stored in the encrypted AppVault. As no snapshot is specified, Trident Protect creates one for you:  
```bash
$ tridentctl-protect create backup bboxbkp1 --app bbox --appvault encrypted-vault -n tpsc15busybox
Backup "bboxbkp1" created.

$ tridentctl-protect get backup -n tpsc15busybox
+----------+------+----------------+-----------+-------+-------+
|   NAME   | APP  | RECLAIM POLICY |   STATE   | ERROR |  AGE  |
+----------+------+----------------+-----------+-------+-------+
| bboxbkp1 | bbox | Retain         | Completed |       | 1m42s |
+----------+------+----------------+-----------+-------+-------+
```
Wait for the state `Completed` before continuing.  

If you have the _aws_ CLI configured with the keys of the second bucket (profile _s3lod2_, see Scenario10), you can browse the bucket and see what was stored:  
```bash
$ BKP1PATH=$(kubectl get backup bboxbkp1 -n tpsc15busybox -o jsonpath='{.status.appArchivePath}') && echo $BKP1PATH
bbox_<application-uid>/backups/bboxbkp1_<backup-uid>

$ aws s3 ls --profile s3lod2 --no-verify-ssl --endpoint-url http://192.168.0.231 s3://s3lod2/ --recursive | grep -v kopia
2026-12-10 14:08:12         39 appVault.json
2026-12-10 14:12:07       1553 bbox_2cfa1aeb-8100-4d65-85db-0610dcd0e2bc/backups/bboxbkp1_33fc0ff0-dec6-4085-b87d-0798c8ed36d0/application.json
2026-12-10 14:13:29       5886 bbox_2cfa1aeb-8100-4d65-85db-0610dcd0e2bc/backups/bboxbkp1_33fc0ff0-dec6-4085-b87d-0798c8ed36d0/backup.json
2026-12-10 14:12:07         55 bbox_2cfa1aeb-8100-4d65-85db-0610dcd0e2bc/backups/bboxbkp1_33fc0ff0-dec6-4085-b87d-0798c8ed36d0/exec_hooks.json
2026-12-10 14:13:28       2577 bbox_2cfa1aeb-8100-4d65-85db-0610dcd0e2bc/backups/bboxbkp1_33fc0ff0-dec6-4085-b87d-0798c8ed36d0/post_backup_execHooksRun.json
2026-12-10 14:12:07       2670 bbox_2cfa1aeb-8100-4d65-85db-0610dcd0e2bc/backups/bboxbkp1_33fc0ff0-dec6-4085-b87d-0798c8ed36d0/post_snapshot_execHooksRun.json
2026-12-10 14:12:08       2575 bbox_2cfa1aeb-8100-4d65-85db-0610dcd0e2bc/backups/bboxbkp1_33fc0ff0-dec6-4085-b87d-0798c8ed36d0/pre_backup_execHooksRun.json
2026-12-10 14:12:07       2693 bbox_2cfa1aeb-8100-4d65-85db-0610dcd0e2bc/backups/bboxbkp1_33fc0ff0-dec6-4085-b87d-0798c8ed36d0/pre_snapshot_execHooksRun.json
2026-12-10 14:12:07       2640 bbox_2cfa1aeb-8100-4d65-85db-0610dcd0e2bc/backups/bboxbkp1_33fc0ff0-dec6-4085-b87d-0798c8ed36d0/resource_backup.json
2026-12-10 14:12:07      10236 bbox_2cfa1aeb-8100-4d65-85db-0610dcd0e2bc/backups/bboxbkp1_33fc0ff0-dec6-4085-b87d-0798c8ed36d0/resource_backup.tar.gz
2026-12-10 14:12:07       6739 bbox_2cfa1aeb-8100-4d65-85db-0610dcd0e2bc/backups/bboxbkp1_33fc0ff0-dec6-4085-b87d-0798c8ed36d0/resource_backup_summary.json
2026-12-10 14:12:07       5888 bbox_2cfa1aeb-8100-4d65-85db-0610dcd0e2bc/backups/bboxbkp1_33fc0ff0-dec6-4085-b87d-0798c8ed36d0/snapshot.json
2026-12-10 14:12:07       1126 bbox_2cfa1aeb-8100-4d65-85db-0610dcd0e2bc/backups/bboxbkp1_33fc0ff0-dec6-4085-b87d-0798c8ed36d0/volume_snapshot_classes.json
2026-12-10 14:12:07       1862 bbox_2cfa1aeb-8100-4d65-85db-0610dcd0e2bc/backups/bboxbkp1_33fc0ff0-dec6-4085-b87d-0798c8ed36d0/volume_snapshot_contents.json
2026-12-10 14:12:07       2319 bbox_2cfa1aeb-8100-4d65-85db-0610dcd0e2bc/backups/bboxbkp1_33fc0ff0-dec6-4085-b87d-0798c8ed36d0/volume_snapshots.json
2026-12-10 14:08:12        191 metadata-key.json

```
Among the objects, you will find _metadata-key.json_. It holds the metadata encryption key, protected by the vault password. Note its date, as it will change during the rotation:  
```bash
$ aws s3 ls --profile s3lod2 --no-verify-ssl --endpoint-url http://192.168.0.231 s3://s3lod2/ --recursive | grep metadata-key
2026-12-10 14:08:12        191 metadata-key.json
```
The metadata files of the backup should no longer be readable as-is. For instance:  
```bash
$ aws s3 cp --profile s3lod2 --no-verify-ssl --endpoint-url http://192.168.0.231 s3://s3lod2/$BKP1PATH/application.json - | file -
/dev/stdin: data

$ aws s3 cp --profile s3lod2 --no-verify-ssl --endpoint-url http://192.168.0.231 s3://s3lod2/$BKP1PATH/application.json - | head -c 7
TPRBENC
```
`TPRBENC` means encrypted!  

Compare with a backup stored in the non-encrypted _ontap-vault_ (Scenario05), where the same file is plain JSON. The result would look like the following:  
```bash
$ aws s3 cp --no-verify-ssl --endpoint-url http://192.168.0.230 s3://s3lod/$BKPPATH/application.json - | file -
/dev/stdin: JSON data
```

## E. First restore, to a new namespace

Before touching the password, let's make sure we can restore from this encrypted AppVault.  
The target namespace must exist. We need the path of the backup in the AppVault:  
```bash
$ kubectl create ns tpsc15busyboxbr1
namespace/tpsc15busyboxbr1 created

$ tridentctl-protect get appvaultcontent encrypted-vault --app bbox --show-resources backup --show-paths -n trident-protect
+---------+------+--------+----------+---------------+-----------+-------+---------------------------+---------------------------+------------------------------------------------------+
| CLUSTER | APP  |  TYPE  |   NAME   |   NAMESPACE   |   STATE   | ERROR |          CREATED          |         COMPLETED         |                         PATH                         |
+---------+------+--------+----------+---------------+-----------+-------+---------------------------+---------------------------+------------------------------------------------------+
| lod1    | bbox | backup | bboxbkp1 | tpsc15busybox | Completed |       | 2026-12-03 16:10:21 (UTC) | 2026-12-03 16:11:58 (UTC) | bbox_2cfa1aeb-8100-4d65-85db-0610dcd0e2bc/backups/bboxbkp1_33fc0ff0-dec6-4085-b87d-0798c8ed36d0 |
+---------+------+--------+----------+---------------+-----------+-------+---------------------------+---------------------------+------------------------------------------------------+

$ BKP1PATH=$(tridentctl-protect get appvaultcontent encrypted-vault --app bbox --show-resources backup --show-paths -n trident-protect | grep bboxbkp1 | awk -F '|' '{gsub(/ /,"",$(NF-1)); print $(NF-1)}') && echo $BKP1PATH
bbox_2cfa1aeb-8100-4d65-85db-0610dcd0e2bc/backups/bboxbkp1_33fc0ff0-dec6-4085-b87d-0798c8ed36d0
```
Let's restore the backup in the new namespace:  
```bash
$ tridentctl-protect create br bboxbr1 -n tpsc15busyboxbr1 \
  --namespace-mapping tpsc15busybox:tpsc15busyboxbr1 \
  --appvault encrypted-vault \
  --path $BKP1PATH
BackupRestore "bboxbr1" created.

$ tridentctl-protect get br -n tpsc15busyboxbr1
+---------+-----------------+-----------+-------+-----+
|  NAME   |    APPVAULT     |   STATE   | ERROR | AGE |
+---------+-----------------+-----------+-------+-----+
| bboxbr1 | encrypted-vault | Completed |       | 52s |
+---------+-----------------+-----------+-------+-----+
```
The path is the last column of the table, which is what the _awk_ command extracts. It is the same value as the `status.appArchivePath` of the Backup resource.  

Both the data & the secret should be there:  
```bash
$ kubectl get -n tpsc15busyboxbr1 pod,pvc,secret
NAME                          READY   STATUS    RESTARTS   AGE
pod/busybox-9c89b6d4b-rx4mc   1/1     Running   0          32s

NAME                           STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS        VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/mydata   Bound    pvc-668dadd6-df14-4030-b561-fe9a2b50f2c4   1Gi        RWX            storage-class-nfs   <unset>                 40s

NAME                     TYPE     DATA   AGE
secret/app-credentials   Opaque   1      32s

$ kubectl exec -n tpsc15busyboxbr1 $(kubectl get pod -n tpsc15busyboxbr1 -o name) -- more /data/file.txt
bbox test1 - written BEFORE the password rotation

$ kubectl get secret app-credentials -n tpsc15busyboxbr1 -o jsonpath='{.data.dbpassword}' | base64 -d; echo
S3cr3t-App-Passw0rd
```
The encrypted AppVault works exactly like a regular one. The encryption is transparent for the restore.  

## F. Rotate the vault password

Time to change the password.  
First, **do not touch the current secret** (_vault-password_). Trident Protect needs it to open the existing data until the rotation is over.  
Create a **new secret, with a different name**:  
```bash
kubectl -n trident-protect create secret generic vault-password-new \
  --from-literal=VAULT_PASSWORD='LoD-Vault-Pass-2-rotated'
```
Then, in a single patch, enable the rotation and point the AppVault to the new secret.  
`spec.enableRotation` is a safety switch: if it is not `true`, the AppVault reports that rotation is disabled & the password is not changed.  
```bash
$ kubectl -n trident-protect patch appvault encrypted-vault --type merge --patch '
spec:
  enableRotation: true
  vaultPasswordSecretRef: vault-password-new
'
appvault.protect.trident.netapp.io/encrypted-vault patched
```
What Trident Protect does:  
- waits for running backup & restore jobs on this AppVault to finish  
- protects the metadata key (_metadata-key.json_) with the new password. The archives are not rewritten.  
- finds every Kopia & Restic repository in the AppVault and moves them to the new password. Repositories used by a running job are skipped and retried later.  
- suspends the enabled schedules that use this AppVault (_spec.enabled=false_ + annotation _protect.trident.netapp.io/vault-password-rotation-suspended_) and enables them again at the end. We have no schedule in this scenario.  

## G. Monitor the rotation

The progress is in the `status.vaultPasswordRotation` section of the AppVault:  
```bash
kubectl -n trident-protect get appvault encrypted-vault -o yaml
```
While it is running, you will see something like this:  
```yaml
status:
  vaultPasswordRotation:
    state: Rotating
    rotated: 3
    pending: 1
    message: <message>
```
- **state**: current state of the rotation  
- **rotated**: number of repositories that now use the new password  
- **pending**: number of repositories skipped because a backup or restore is using them  
- **message**: latest progress, or failure, message  

With such a small application, the rotation is very fast and you may miss the _Rotating_ state. A small loop prints the 3 elements that matter until the rotation is over:  
```bash
for i in $(seq 1 30); do
  kubectl get appvault encrypted-vault -n trident-protect -o jsonpath='{"current : "}{.status.repositoryPasswordSecretRef}{"\nprevious: "}{.status.previousRepositoryPasswordSecretRef}{"\nrotation: "}{.status.vaultPasswordRotation}{"\n\n"}'
  sleep 3
done
```
The rotation is **complete** when all of the following are true:  
- `status.vaultPasswordRotation` is no longer present  
- `status.previousRepositoryPasswordSecretRef` is empty  
- `status.repositoryPasswordSecretRef` equals `spec.vaultPasswordSecretRef`  
```bash
$ kubectl get appvault encrypted-vault -n trident-protect -o jsonpath='{"current : "}{.status.repositoryPasswordSecretRef}{"\nprevious: "}{.status.previousRepositoryPasswordSecretRef}{"\nrotation: "}{.status.vaultPasswordRotation}{"\n"}'
current : vault-password-new
previous:
rotation:

$ tridentctl-protect get appvault encrypted-vault -n trident-protect
+-----------------+----------+-----------+-------+---------+-----+
|      NAME       | PROVIDER |   STATE   | ERROR | MESSAGE | AGE |
+-----------------+----------+-----------+-------+---------+-----+
| encrypted-vault | OntapS3  | Available |       |         | 14m |
+-----------------+----------+-----------+-------+---------+-----+
```
You can also see the effect in the bucket. The key file has a new date, while the archives of the first backup were not rewritten:  
```bash
aws s3 ls --profile s3lod2 --no-verify-ssl --endpoint-url http://192.168.0.231 s3://s3lod2/ --recursive | grep -E "metadata-key|application.json"
2026-12-10 14:12:07       1553 bbox_2cfa1aeb-8100-4d65-85db-0610dcd0e2bc/backups/bboxbkp1_33fc0ff0-dec6-4085-b87d-0798c8ed36d0/application.json
2026-12-10 14:29:00        191 metadata-key.json
```
If the rotation does not finish:  
- it does not start: `spec.enableRotation` is probably `false`. Set it to `true`, then set `spec.vaultPasswordSecretRef` to the new secret.  
- repositories stay _pending_: backup or restore jobs are still using them. Wait, Trident Protect retries automatically.  
- the _message_ field reports a failure: fix what it describes. The rotation resumes where it stopped.  
- a rotation was started with another AppVault on the same bucket and prefix: only one AppVault can rotate at a time (lock file _password-rotation.lock_). See the end of the product documentation.  

Once the rotation is over, the previous secret is no longer needed, and the AppVault no longer needs the rotation switch:  
```bash
kubectl -n trident-protect delete secret vault-password
kubectl -n trident-protect patch appvault encrypted-vault --type merge --patch '{"spec":{"enableRotation":false}}'
```
Deleting the old secret is a good way to prove that nothing relies on it anymore: all the following steps work with the new password only.  

## H. Second backup

Let's add a second line of data, so that the 2 backups can be told apart, then create a new backup:  
```bash
$ kubectl exec -n tpsc15busybox $(kubectl get pod -n tpsc15busybox -o name) -- sh -c 'echo "bbox test2 - written AFTER the password rotation" >> /data/file.txt'
$ kubectl exec -n tpsc15busybox $(kubectl get pod -n tpsc15busybox -o name) -- more /data/file.txt
bbox test1 - written BEFORE the password rotation
bbox test2 - written AFTER the password rotation

$ tridentctl-protect create backup bboxbkp2 --app bbox --appvault encrypted-vault -n tpsc15busybox
Backup "bboxbkp2" created.

$ tridentctl-protect get backup -n tpsc15busybox
+----------+------+----------------+-----------+-------+-------+
|   NAME   | APP  | RECLAIM POLICY |   STATE   | ERROR |  AGE  |
+----------+------+----------------+-----------+-------+-------+
| bboxbkp1 | bbox | Retain         | Completed |       | 12m   |
| bboxbkp2 | bbox | Retain         | Completed |       | 1m38s |
+----------+------+----------------+-----------+-------+-------+
```

## I. Restore both backups to different namespaces

Both backups must be restorable with the new password only:  
- _bboxbkp1_, created **before** the rotation, encrypted & stored with the old password  
- _bboxbkp2_, created **after** the rotation  

First, the paths of the 2 backups:  
```bash
BKP1PATH=$(tridentctl-protect get appvaultcontent encrypted-vault --app bbox --show-resources backup --show-paths -n trident-protect | grep bboxbkp1 | awk -F '|' '{gsub(/ /,"",$(NF-1)); print $(NF-1)}') && echo $BKP1PATH
BKP2PATH=$(tridentctl-protect get appvaultcontent encrypted-vault --app bbox --show-resources backup --show-paths -n trident-protect | grep bboxbkp2 | awk -F '|' '{gsub(/ /,"",$(NF-1)); print $(NF-1)}') && echo $BKP2PATH
```
Then restore each one:  
```bash
$ tridentctl-protect create br bboxbr2 -n tpsc15busyboxbr2 \
  --namespace-mapping tpsc15busybox:tpsc15busyboxbr2 \
  --appvault encrypted-vault \
  --path $BKP1PATH
BackupRestore "bboxbr2" created.

$ tridentctl-protect create br bboxbr3 -n tpsc15busyboxbr3 \
  --namespace-mapping tpsc15busybox:tpsc15busyboxbr3 \
  --appvault encrypted-vault \
  --path $BKP2PATH
BackupRestore "bboxbr3" created.

$ tridentctl-protect get br -n tpsc15busyboxbr2
+---------+-----------------+-----------+-------+-----+
|  NAME   |    APPVAULT     |   STATE   | ERROR | AGE |
+---------+-----------------+-----------+-------+-----+
| bboxbr2 | encrypted-vault | Completed |       | 49s |
+---------+-----------------+-----------+-------+-----+

$ tridentctl-protect get br -n tpsc15busyboxbr3
+---------+-----------------+-----------+-------+-----+
|  NAME   |    APPVAULT     |   STATE   | ERROR | AGE |
+---------+-----------------+-----------+-------+-----+
| bboxbr3 | encrypted-vault | Completed |       | 51s |
+---------+-----------------+-----------+-------+-----+
```
Let's check the content of both restored volumes & secrets:  
```bash
$ kubectl exec -n tpsc15busyboxbr2 $(kubectl get pod -n tpsc15busyboxbr2 -o name) -- more /data/file.txt
bbox test1 - written BEFORE the password rotation

$ kubectl exec -n tpsc15busyboxbr3 $(kubectl get pod -n tpsc15busyboxbr3 -o name) -- more /data/file.txt
bbox test1 - written BEFORE the password rotation
bbox test2 - written AFTER the password rotation

$ for ns in tpsc15busyboxbr2 tpsc15busyboxbr3; do kubectl get secret app-credentials -n $ns -o jsonpath='{.data.dbpassword}' | base64 -d; echo; done
S3cr3t-App-Passw0rd
S3cr3t-App-Passw0rd
```
The first backup (old password) holds a single line, the second one (new password) holds both. The secret is restored in both cases.  

Tadaaa!

The 2 backups, created on each side of the password rotation, are restored from the same AppVault without rewriting any archive. Only the key protecting them was moved to the new password.  

## J. Cleanup (optional)

```bash
kubectl delete ns tpsc15busybox tpsc15busyboxbr1 tpsc15busyboxbr2 tpsc15busyboxbr3
```
Backups have the _Retain_ reclaim policy, so their content stays in the bucket after the namespaces are gone.  
Keep in mind that, to restore these backups later (or on another cluster), you need the AppVault **and** the current vault password (_vault-password-new_). Do not lose it: without it, the metadata and the repositories cannot be opened.  
