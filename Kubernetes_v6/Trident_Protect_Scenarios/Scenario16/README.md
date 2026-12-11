#########################################################################################
# SCENARIO 16: Inspecting snapshot and backup resources with ResourceViewer
#########################################################################################

Before restoring a snapshot or a backup — especially when performing a **selective restore** (as in [Scenario07](../Scenario07/)) — it is often useful to inspect which Kubernetes resources are actually stored inside it.  
Trident Protect provides the `ResourceViewer` custom resource (`protect.trident.netapp.io/v1`) for this purpose:  
- It lists all Kubernetes resources captured in a **Snapshot** (`spec.snapshotRef`) or a **Backup** (`spec.backupRef`).  
- It optionally accepts a `spec.definition.resourceFilter` block to **preview a selective restore** before running it.  
- The `ResourceViewer` must be created in the **same namespace** as the referenced `Snapshot` or `Backup`.  

Prerequisites, already covered by the previous scenarios:  
- Trident and Trident Protect on the primary Kubernetes cluster ([Scenario01](../Scenario01/) & [Scenario02](../Scenario02/)).  
- The AppVault `ontap-vault` ([Scenario03](../Scenario03/)).  
- The storage class `storage-class-nfs` & a VolumeSnapshotClass.  
- The _tridentctl-protect_ CLI & `jq`.  

Everything runs on the primary host (_RHEL3_), on a single Kubernetes cluster.

If you have not yet read the [Addenda08](../../Addendum/Addenda08) about the Docker Hub management, it would be a good time to do so.  
The shell script *scenario16_pull_images.sh* pulls the Busybox image used here and pushes it to the local private registry:  
```bash
sh scenario16_pull_images.sh
```

## A. Deploy Busybox & define the application

The manifest creates the namespace `tpsc16rv`, a secret (`app-credentials`), a PVC (`mydata`), and a Busybox deployment:  
```bash
$ kubectl create -f busybox.yaml
namespace/tpsc16rv created
secret/app-credentials created
persistentvolumeclaim/mydata created
deployment.apps/busybox created

$ kubectl get -n tpsc16rv pod,pvc,secret
NAME                          READY   STATUS    RESTARTS   AGE
pod/busybox-577b76db6f-xvqjd   1/1     Running   0          35s

NAME                           STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS        VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/mydata   Bound    pvc-762e4668-7229-49db-a278-0af27528f17c   1Gi        RWX            storage-class-nfs   <unset>                 35s

NAME                     TYPE     DATA   AGE
secret/app-credentials   Opaque   1      35s
```

Define the Trident Protect application for the namespace:  
```bash
$ tridentctl-protect create app bboxrv --namespaces tpsc16rv -n tpsc16rv
Application "bboxrv" created.

$ tridentctl-protect get app -n tpsc16rv
+--------+------------+-------+-----+
|  NAME  | NAMESPACES | STATE | AGE |
+--------+------------+-------+-----+
| bboxrv | tpsc16rv   | Ready | 10s |
+--------+------------+-------+-----+
```

## B. Create a snapshot and a backup

Create a snapshot and a backup of `bboxrv` so we can inspect both with `ResourceViewer`:  
```bash
$ tridentctl-protect create snapshot bboxrvsnap1 --app bboxrv --appvault ontap-vault -n tpsc16rv
Snapshot "bboxrvsnap1" created.

$ tridentctl-protect create backup bboxrvbkp1 --app bboxrv --appvault ontap-vault --data-mover kopia -n tpsc16rv
Backup "bboxrvbkp1" created.
```
Wait for both to reach the `Completed` state:  
```bash
$ tridentctl-protect get snapshot -n tpsc16rv
+-------------+--------+----------------+-----------+-------+-----+
|    NAME     |  APP   | RECLAIM POLICY |   STATE   | ERROR | AGE |
+-------------+--------+----------------+-----------+-------+-----+
| bboxrvsnap1 | bboxrv | Delete         | Completed |       | 35s |
+-------------+--------+----------------+-----------+-------+-----+

$ tridentctl-protect get backup -n tpsc16rv
+------------+--------+----------------+-----------+-------+-------+
|    NAME    |  APP   | RECLAIM POLICY |   STATE   | ERROR |  AGE  |
+------------+--------+----------------+-----------+-------+-------+
| bboxrvbkp1 | bboxrv | Retain         | Completed |       | 1m10s |
+------------+--------+----------------+-----------+-------+-------+
```

## C. List all resources in a backup

Create a `ResourceViewer` referencing `bboxrvbkp1` in the same namespace (`tpsc16rv`):  
```bash
cat << EOF | kubectl apply -f -
apiVersion: protect.trident.netapp.io/v1
kind: ResourceViewer
metadata:
  name: rv-bboxrvbkp1
  namespace: tpsc16rv
spec:
  backupRef: bboxrvbkp1
EOF
```

Wait for the `STATE` to become `Done`:  
```bash
$ kubectl get -n tpsc16rv resourceviewer
NAME            STATE   MESSAGE                             AGE
rv-bboxrvbkp1   Done    Processing completed successfully   18s
```

Inspect `.status.data` with `jq` to see every Kubernetes resource stored in the backup, grouped by API group/version/kind (with `r` for resource namespace/name and `l` for labels):  
```bash
$ kubectl get -n tpsc16rv resourceviewer rv-bboxrvbkp1 -o jsonpath='{.status.data}' | jq
{
  "apps/v1/Deployment": [
    {
      "r": "tpsc16rv/busybox",
      "l": {
        "app": "busybox"
      }
    }
  ],
  "apps/v1/ReplicaSet": [
    {
      "r": "tpsc16rv/busybox-796cc96f6c",
      "l": {
        "app": "busybox",
        "app.kubernetes.io/name": "tpsc16rv",
        "pod-template-hash": "796cc96f6c"
      }
    }
  ],
  "coordination.k8s.io/v1/Lease": [
    {
      "r": "tpsc16rv/application-04bb5651-887b-40ac-aac1-b79c620efe4f-snapshot"
    }
  ],
  "rbac.authorization.k8s.io/v1/ClusterRole": [
    {
      "r": "/cdi.kubevirt.io:config-reader",
      "l": {
        "app": "containerized-data-importer",
        "app.kubernetes.io/component": "storage",
        "app.kubernetes.io/managed-by": "cdi-operator",
        "cdi.kubevirt.io": "",
        "operator.cdi.kubevirt.io/createVersion": "v1.63.1"
      }
    },
    {
      "r": "/instancetype.kubevirt.io:view",
      "l": {
        "app.kubernetes.io/component": "kubevirt",
        "app.kubernetes.io/managed-by": "virt-operator",
        "kubevirt.io": ""
      }
    },
    {
      "r": "/kubevirt.io:default",
      "l": {
        "app.kubernetes.io/component": "kubevirt",
        "app.kubernetes.io/managed-by": "virt-operator",
        "kubernetes.io/bootstrapping": "rbac-defaults",
        "kubevirt.io": ""
      }
    },
    {
      "r": "/system:basic-user",
      "l": {
        "kubernetes.io/bootstrapping": "rbac-defaults"
      }
    },
    {
      "r": "/system:discovery",
      "l": {
        "kubernetes.io/bootstrapping": "rbac-defaults"
      }
    },
    {
      "r": "/system:public-info-viewer",
      "l": {
        "kubernetes.io/bootstrapping": "rbac-defaults"
      }
    },
    {
      "r": "/system:service-account-issuer-discovery",
      "l": {
        "kubernetes.io/bootstrapping": "rbac-defaults"
      }
    }
  ],
  "rbac.authorization.k8s.io/v1/ClusterRoleBinding": [
    {
      "r": "/cdi.kubevirt.io:config-reader",
      "l": {
        "app": "containerized-data-importer",
        "app.kubernetes.io/component": "storage",
        "app.kubernetes.io/managed-by": "cdi-operator",
        "cdi.kubevirt.io": "",
        "operator.cdi.kubevirt.io/createVersion": "v1.63.1"
      }
    },
    {
      "r": "/instancetype.kubevirt.io:view",
      "l": {
        "app.kubernetes.io/component": "kubevirt",
        "app.kubernetes.io/managed-by": "virt-operator",
        "kubevirt.io": ""
      }
    },
    {
      "r": "/kubevirt.io:default",
      "l": {
        "app.kubernetes.io/component": "kubevirt",
        "app.kubernetes.io/managed-by": "virt-operator",
        "kubevirt.io": ""
      }
    },
    {
      "r": "/system:basic-user",
      "l": {
        "kubernetes.io/bootstrapping": "rbac-defaults"
      }
    },
    {
      "r": "/system:discovery",
      "l": {
        "kubernetes.io/bootstrapping": "rbac-defaults"
      }
    },
    {
      "r": "/system:public-info-viewer",
      "l": {
        "kubernetes.io/bootstrapping": "rbac-defaults"
      }
    },
    {
      "r": "/system:service-account-issuer-discovery",
      "l": {
        "kubernetes.io/bootstrapping": "rbac-defaults"
      }
    }
  ],
  "snapshot.storage.k8s.io/v1/VolumeSnapshotClass": [
    {
      "r": "/csi-snap-class"
    }
  ],
  "trident.netapp.io/v1/TridentBackend": [
    {
      "r": "trident/tbe-h6qn8"
    }
  ],
  "trident.netapp.io/v1/TridentVolume": [
    {
      "r": "trident/pvc-760f6d9c-90c3-4477-a38a-22a432abe40c"
    }
  ],
  "v1/ConfigMap": [
    {
      "r": "tpsc16rv/kube-root-ca.crt"
    }
  ],
  "v1/Namespace": [
    {
      "r": "/tpsc16rv",
      "l": {
        "kubernetes.io/metadata.name": "tpsc16rv"
      }
    }
  ],
  "v1/PersistentVolume": [
    {
      "r": "/pvc-760f6d9c-90c3-4477-a38a-22a432abe40c"
    }
  ],
  "v1/PersistentVolumeClaim": [
    {
      "r": "tpsc16rv/mydata",
      "l": {
        "app": "busybox"
      }
    }
  ],
  "v1/Pod": [
    {
      "r": "tpsc16rv/busybox-796cc96f6c-6xsvg",
      "l": {
        "app": "busybox",
        "app.kubernetes.io/name": "tpsc16rv",
        "pod-template-hash": "796cc96f6c"
      }
    }
  ],
  "v1/Secret": [
    {
      "r": "tpsc16rv/app-credentials",
      "l": {
        "app": "busybox"
      }
    }
  ],
  "v1/ServiceAccount": [
    {
      "r": "tpsc16rv/default"
    }
  ]
}

```
> Cluster-scoped resources referenced by the application (such as `ClusterRole` and `ClusterRoleBinding` objects if present) are also listed, with a leading `/` indicating no namespace.

## D. List all resources in a snapshot

`ResourceViewer` works the exact same way for a `Snapshot` by using `spec.snapshotRef` instead of `spec.backupRef`:  
```bash
cat << EOF | kubectl apply -f -
apiVersion: protect.trident.netapp.io/v1
kind: ResourceViewer
metadata:
  name: rv-bboxrvsnap1
  namespace: tpsc16rv
spec:
  snapshotRef: bboxrvsnap1
EOF
```

Check its state and view the resources:  
```bash
$ kubectl get -n tpsc16rv resourceviewer rv-bboxrvsnap1
NAME             STATE   MESSAGE                             AGE
rv-bboxrvsnap1   Done    Processing completed successfully   12s

$ kubectl get -n tpsc16rv resourceviewer rv-bboxrvsnap1 -o jsonpath='{.status.data}' | jq 'keys'
[
  "apps/v1/Deployment",
  "apps/v1/ReplicaSet",
  "coordination.k8s.io/v1/Lease",
  "snapshot.storage.k8s.io/v1/VolumeSnapshotClass",
  "trident.netapp.io/v1/TridentBackend",
  "trident.netapp.io/v1/TridentVolume",
  "v1/ConfigMap",
  "v1/Namespace",
  "v1/PersistentVolume",
  "v1/PersistentVolumeClaim",
  "v1/Pod",
  "v1/Secret",
  "v1/ServiceAccount"
]
```

## E. Preview a selective restore with `resourceFilter`

You can add `spec.definition.resourceFilter` to preview exactly which resources would be selected by a `BackupRestore` or `SnapshotRestore` filter (`resourceSelectionCriteria: Include` or `Exclude`).

For example, to preview restoring only the `PersistentVolumeClaim` from `bboxrvbkp1`:  
```bash
cat << EOF | kubectl apply -f -
apiVersion: protect.trident.netapp.io/v1
kind: ResourceViewer
metadata:
  name: rv-bboxrvbkp2
  namespace: tpsc16rv
spec:
  backupRef: bboxrvbkp1
  definition:
    resourceFilter:
      resourceSelectionCriteria: Include
      resourceMatchers:
        - version: v1
          kind: PersistentVolumeClaim
EOF
```

Check the state and inspect the filtered output:  
```bash
$ kubectl get -n tpsc16rv resourceviewer
NAME             STATE   MESSAGE                             AGE
rv-bboxrvbkp1    Done    Processing completed successfully   5m5s
rv-bboxrvbkp2    Done    Processing completed successfully   7s
rv-bboxrvsnap1   Done    Processing completed successfully   3m12s

$ kubectl get -n tpsc16rv resourceviewer rv-bboxrvbkp2 -o jsonpath='{.status.data}' | jq
{
  "v1/Namespace": [
    {
      "r": "/tpsc16rv",
      "l": {
        "kubernetes.io/metadata.name": "tpsc16rv"
      }
    }
  ],
  "v1/PersistentVolumeClaim": [
    {
      "r": "tpsc16rv/mydata",
      "l": {
        "app": "busybox"
      }
    }
  ]
}
```

Similarly, you can filter on any API group, version, and kind — for instance `apps/v1/Deployment`:  
```bash
cat << EOF | kubectl apply -f -
apiVersion: protect.trident.netapp.io/v1
kind: ResourceViewer
metadata:
  name: rv-bboxrvbkp3
  namespace: tpsc16rv
spec:
  backupRef: bboxrvbkp1
  definition:
    resourceFilter:
      resourceSelectionCriteria: Include
      resourceMatchers:
        - group: apps
          version: v1
          kind: Deployment
EOF

$ kubectl get -n tpsc16rv resourceviewer rv-bboxrvbkp3 -o jsonpath='{.status.data}' | jq
{
  "apps/v1/Deployment": [
    {
      "r": "tpsc16rv/busybox",
      "l": {
        "app": "busybox"
      }
    }
  ],
  "apps/v1/ReplicaSet": [
    {
      "r": "tpsc16rv/busybox-796cc96f6c",
      "l": {
        "app": "busybox",
        "app.kubernetes.io/name": "tpsc16rv",
        "pod-template-hash": "796cc96f6c"
      }
    }
  ],
  "v1/Namespace": [
    {
      "r": "/tpsc16rv",
      "l": {
        "kubernetes.io/metadata.name": "tpsc16rv"
      }
    }
  ],
  "v1/PersistentVolumeClaim": [
    {
      "r": "tpsc16rv/mydata",
      "l": {
        "app": "busybox"
      }
    }
  ],
  "v1/Pod": [
    {
      "r": "tpsc16rv/busybox-796cc96f6c-6xsvg",
      "l": {
        "app": "busybox",
        "app.kubernetes.io/name": "tpsc16rv",
        "pod-template-hash": "796cc96f6c"
      }
    }
  ],
  "v1/ServiceAccount": [
    {
      "r": "tpsc16rv/default"
    }
  ]
}

```

## F. Cleanup (optional)

```bash
kubectl delete ns tpsc16rv
```
