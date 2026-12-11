#########################################################################################
# SCENARIO 15: AppVault encryption (data mover secret & metadata encryption)
#########################################################################################

When Trident Protect backs up an application to an AppVault, two kinds of data are written to the bucket:  
- **Volume data**, stored in **Kopia** or **Restic** repositories  
- **Application metadata** (application definition, Kubernetes resources, **including Secrets**)  

Trident Protect provides two ways to protect this data with custom passwords:  

1. **Data mover repository password (`spec.dataMoverPasswordSecretRef`)**: lets you provide custom passwords (`KOPIA_PASSWORD` and/or `RESTIC_PASSWORD`) to encrypt the Kopia/Restic volume data repositories instead of the built-in default password. Application metadata is **not** encrypted by this method. Kept for backward compatibility.  
2. **AppVault metadata encryption & vault password (`spec.vaultPasswordSecretRef`)**: encrypts application metadata (including Secrets) **and** uses a single `VAULT_PASSWORD` to protect both the metadata encryption key and every Kopia/Restic repository in the AppVault, with built-in **password rotation** (no archive rewrite). Recommended for new AppVaults.  

> **Recommended:** use `--vault-password-secret-ref` (`spec.vaultPasswordSecretRef`) to encrypt the content of the AppVault. It covers both the application metadata and the data mover repositories, and it is the only method that supports password rotation. The `--data-mover-password-secret-ref` (`spec.dataMoverPasswordSecretRef`) method only encrypts the volume data and is kept for backward compatibility.  

With `vaultPasswordSecretRef`, that Secret's `VAULT_PASSWORD` becomes the Kopia/Restic repository password once any rotation finishes. At that point `status.repositoryPasswordSecretRef` equals the vault Secret. Volume data was already encrypted before this. Without a custom Secret, the repositories use the default password.  

Rotating does not re-encrypt data, because the password only wraps a master key. The rotation job runs `kopia repository change-password` and `restic key passwd` per repository. Metadata archives only rewrap their key. So rotation time grows with the number of repositories, not with the amount of data (TB). Schedules pause while it runs.  

Prerequisites, already covered by the previous scenarios:  
- Trident and Trident Protect on the primary Kubernetes cluster ([Scenario01](../Scenario01/) & [Scenario02](../Scenario02/)).  
- The storage class `storage-class-nfs` & a VolumeSnapshotClass.  
- The _tridentctl-protect_ CLI.  
- The _aws_ CLI configured to browse the bucket ([Scenario03](../Scenario03/)), which is optional but useful here.  
- A **dedicated bucket**: the second bucket _s3lod2_ (SVM _svm_s3_2_) created in [Scenario10](../Scenario10/). The bucket keys are in */root/ansible_S3_SVM2_result.txt*. If you do not have it yet, follow the first chapter of Scenario10 (_Second Bucket Creation_).  

> If you ran the second part of Scenario10, the bucket _s3lod2_ is the destination of a SnapMirror relationship and is read-only. Delete the relationship (_scenario10_snapmirror_delete.yaml_) before going any further. Starting with an empty bucket gives the cleanest result.

Everything runs on the primary host (_RHEL3_), on a single Kubernetes cluster.

If you have not yet read the [Addenda08](../../Addendum/Addenda08) about the Docker Hub management, it would be a good time to do so.  
The shell script *scenario15_pull_images.sh* pulls the Busybox image used in both chapters and pushes it to the local private registry:  
```bash
sh scenario15_pull_images.sh
```

There are two chapters in this scenario (each can be run independently):  
[1.](./1_DataMover_Secret/) Data mover repository password (Kopia / Restic)  
[2.](./2_Metadata_Encryption/) AppVault metadata encryption & vault password rotation  
