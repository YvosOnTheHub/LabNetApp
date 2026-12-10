#########################################################################################
# SCENARIO 14 (scheduled variant): Fail over to an older snapshot, with a 5-minute schedule
#########################################################################################

By default, promoting an AppMirrorRelationship brings the application online on the destination from the **most recently transferred** snapshot.  
This scenario is the scheduled twin of [Scenario14](../). The story is the same Busybox one: write data, let it be protected, change the data, let it be protected again, then fail over to the **previous** good copy.  
The difference is that **nobody takes a snapshot by hand**. A Trident Protect `Schedule` creates a snapshot every 5 minutes, and the AppMirrorRelationship replicates every 5 minutes.

The procedure is the one documented in [Fail over to an older snapshot using Trident Protect](https://docs.netapp.com/us-en/trident/trident-protect/trident-protect-failover-older-snapshot.html).

Promoting an older snapshot makes ONTAP delete every destination SnapMirror snapshot that is newer than the one you select. Those copies are no longer valid. The annotation `protect.trident.netapp.io/allow-promotion-with-older-snapshots=true` is how you accept that loss. Without it, Trident Protect refuses the promote and stays in `Promoting` with:

`The snapshot provided is invalid or older than the most recently transferred snapshot`

Prerequisites, already covered by the previous scenarios:

- Trident and Trident Protect on both Kubernetes clusters, with ONTAP backends peered for SnapMirror. Azure NetApp Files and other non-ONTAP backends are not supported.
- The AppVault `ontap-vault` on **both** clusters, pointing at the same bucket ([Scenario03](../../Scenario03/)).
- Storage classes `storage-class-nfs` on the primary cluster and `sc-nfs` on the secondary cluster.
- A VolumeSnapshotClass, as created in [Scenario01](../../Scenario01/).

Commands below run from the primary host (_RHEL3_). Secondary commands use `--kubeconfig=/root/.kube/config_rhel5` or `--context kub2-admin@kub2`.

The Busybox image is the one pushed to the local private registry by the script of the original scenario (see [Addenda08](../../../Addendum/Addenda08)):

```bash
sh ../scenario14_pull_images.sh
```

## Why the timing matters

Two clocks now run in parallel, both every 5 minutes, which is also **the shortest replication interval Trident Protect accepts** for an AppMirrorRelationship:

| Clock | Recurrence | Fires at minutes |
| --- | --- | --- |
| Snapshot `Schedule` on the source | `DTSTART:20250106T000000Z` + `FREQ=MINUTELY;INTERVAL=5` | :00 :05 :10 :15 ... |
| AppMirrorRelationship on the destination | `DTSTART:20250106T000200Z` + `FREQ=MINUTELY;INTERVAL=5` | :02 :07 :12 :17 ... |

The mirror is deliberately offset by **2 minutes** after the schedule. Each replication cycle therefore finds exactly one fresh snapshot to transfer, the one taken 2 minutes earlier. That makes the lab deterministic: one 5-minute window equals one snapshot, equals one replicated recovery point.

The three recovery points of this lab are not named by you, they are named by the schedule. You identify them by **when** they were taken:

| Snapshot | Taken after you... | Content of `/data/file.txt` | Role |
| --- | --- | --- | --- |
| scheduled #1 | wrote line 1 | first line only | early copy, not used for the failover |
| scheduled #2 | wrote line 2 | both lines | the recovery point you promote |
| scheduled #3 | removed the file | file removed | the newest transferred snapshot, the damaged copy |

Count on about **20 minutes** end to end. Sections C to F are mostly waiting for the next :00/:05 and :02/:07 boundaries.

## A. Deploy Busybox

```bash
$ kubectl create -f busybox.yaml
namespace/tpsc14sbusybox created
persistentvolumeclaim/mydata created
deployment.apps/busybox created

$ kubectl get -n tpsc14sbusybox pod,pvc
NAME                          READY   STATUS    RESTARTS   AGE
pod/busybox-7f96d99bc-hj6z9   1/1     Running   0          48s

NAME                           STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS        VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/mydata   Bound    pvc-101f439d-1a29-4c77-a0d2-403c2942fdab   1Gi        RWX            storage-class-nfs   <unset>                 48s
```

## B. First content, application and schedule

Write the initial line and check it. The time of day is stored in the line, it helps later when you match content to snapshots:

```bash
$ kubectl exec -n tpsc14sbusybox $(kubectl get pod -n tpsc14sbusybox -o name) -- sh -c 'echo "bbox test1 - initial content ($(date -u +%H:%M:%S) UTC)" > /data/file.txt'
$ kubectl exec -n tpsc14sbusybox $(kubectl get pod -n tpsc14sbusybox -o name) -- more /data/file.txt
bbox test1 - initial content (10:01:42 UTC)
```

Define the Trident Protect application:

```bash
$ tridentctl-protect create app bbox --namespaces tpsc14sbusybox -n tpsc14sbusybox
Application "bbox" created.
```

Then create the schedule. A 5-minute frequency needs the _Custom_ granularity, so use YAML. Two details matter for this scenario:

- `snapshotRetention` must be **greater than 1**, otherwise the older recovery point is deleted as soon as the next one is taken. This lab uses 5, which is more than the 3 copies it needs.
- `backupRetention: "0"` keeps the schedule snapshot-only. Replication is the protection being tested here, not Kopia backups.

```bash
$ cat << EOF | kubectl apply -f -
apiVersion: protect.trident.netapp.io/v1
kind: Schedule
metadata:
  name: bbox-sched
  namespace: tpsc14sbusybox
spec:
  appVaultRef: ontap-vault
  applicationRef: bbox
  backupRetention: "0"
  dataMover: Kopia
  enabled: true
  granularity: Custom
  recurrenceRule: |-
    DTSTART:20250106T000000Z
    RRULE:FREQ=MINUTELY;INTERVAL=5
  snapshotRetention: "5"
  runImmediately: true
EOF
schedule.protect.trident.netapp.io/bbox-sched created

$ tridentctl-protect get schedule -n tpsc14sbusybox
+------------+------+--------------------------------+---------+-------+-------+-----+
|    NAME    | APP  |            SCHEDULE            | ENABLED | STATE | ERROR | AGE |
+------------+------+--------------------------------+---------+-------+-------+-----+
| bbox-sched | bbox | DTSTART:20250106T000000Z       | true    |       |       | 9s  |
|            |      | RRULE:FREQ=MINUTELY;INTERVAL=5 |         |       |       |     |
+------------+------+--------------------------------+---------+-------+-------+-----+
```

The first snapshot appears at the next :00 or :05. Its name is generated by the schedule, so yours will differ from the examples. Wait until it is `Completed`. A snapshot that is still running is not a valid recovery point:

```bash
$ tridentctl-protect get snapshot -n tpsc14sbusybox
+------------------+------+----------------+-----------+-------+-----+
|       NAME       | APP  | RECLAIM POLICY |   STATE   | ERROR | AGE |
+------------------+------+----------------+-----------+-------+-----+
| bbox-sched-k7m2q | bbox | Delete         | Completed |       | 21s |
+------------------+------+----------------+-----------+-------+-----+
```

This is **scheduled snapshot #1**, with the first line only.

## C. AppMirrorRelationship, offset by 2 minutes

The relationship is created on the **secondary** cluster, in a new namespace.  
The annotation is set at creation time. It can also be added later, just before the promote, with:

```bash
kubectl annotate appmirrorrelationship bboxamr1 -n tpsc14sbusyboxdr \
  protect.trident.netapp.io/allow-promotion-with-older-snapshots="true" \
  --kubeconfig=/root/.kube/config_rhel5
```

Create the namespace, read the source application UID, and apply the relationship. The recurrence is **5 minutes**, starting at minute :02 so it always runs 2 minutes after a scheduled snapshot:

```bash
$ kubectl create ns tpsc14sbusyboxdr --kubeconfig=/root/.kube/config_rhel5
namespace/tpsc14sbusyboxdr created

$ APPID=$(kubectl get application bbox -n tpsc14sbusybox -o=jsonpath='{.metadata.uid}') && echo $APPID
7843511e-6665-4e5d-b7c0-6db66531c0ef

$ cat << EOF | kubectl apply --kubeconfig=/root/.kube/config_rhel5 -f -
apiVersion: protect.trident.netapp.io/v1
kind: AppMirrorRelationship
metadata:
  name: bboxamr1
  namespace: tpsc14sbusyboxdr
  annotations:
    protect.trident.netapp.io/allow-promotion-with-older-snapshots: "true"
spec:
  desiredState: Established
  destinationAppVaultRef: ontap-vault
  namespaceMapping:
  - destination: tpsc14sbusyboxdr
    source: tpsc14sbusybox
  recurrenceRule: |-
    DTSTART:20250106T000200Z
    RRULE:FREQ=MINUTELY;INTERVAL=5
  sourceAppVaultRef: ontap-vault
  sourceApplicationName: bbox
  sourceApplicationUID: $APPID
  storageClassName: sc-nfs
EOF
appmirrorrelationship.protect.trident.netapp.io/bboxamr1 created
```

There is no `tridentctl-protect` command that forces an AppMirrorRelationship to replicate immediately. Each cycle follows `spec.recurrenceRule`. On the destination, Trident Protect creates a `TridentActionMirrorUpdate` (`tamu`) for that cycle. That object updates the volume SnapMirror **and** the relationship copies the snapshot archive into the destination AppVault. Both parts are required before `spec.promotedSnapshot` can name that snapshot.

A `TridentActionMirrorUpdate` created by hand, as in Trident [Scenario24](../../../Trident_Scenarios/Scenario24/2_Volume_Migration/), updates the volume mirror only. The application archive used by `spec.promotedSnapshot` is copied by the AppMirrorRelationship cycle. Let the relationship run that cycle.

Wait for the next :02 or :07. The state must be `Established` and a `tamu` must be `Succeeded`:

```bash
$ tridentctl-protect get amr -n tpsc14sbusyboxdr --context kub2-admin@kub2
+----------+------------+------------------+-----------------+-----------------------+---------------+-------------+-------+-------+
|   NAME   | SOURCE APP | SOURCE APP VAULT | DESTINATION APP | DESTINATION APP VAULT | DESIRED STATE |    STATE    | ERROR |  AGE  |
+----------+------------+------------------+-----------------+-----------------------+---------------+-------------+-------+-------+
| bboxamr1 | bbox       | ontap-vault      | bbox            | ontap-vault           | Established   | Established |       | 1m20s |
+----------+------------+------------------+-----------------+-----------------------+---------------+-------------+-------+-------+

$ kubectl get tamu -n tpsc14sbusyboxdr --kubeconfig=/root/.kube/config_rhel5
NAME                        NAMESPACE          STATE       COMPLETIONTIME
amu-a1b2c3d4-tmr-e5f6a7b8   tpsc14sbusyboxdr   Succeeded   35s

$ kubectl get pvc -n tpsc14sbusyboxdr --kubeconfig=/root/.kube/config_rhel5
NAME     STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
mydata   Bound    pvc-75c144a7-4661-4972-b243-a85f2200d6b1   1Gi        RWX            sc-nfs         <unset>                 1m20s
```

The destination PVC is bound and no pod runs there. The application stays on the source until the promote.

Check that scheduled snapshot #1 landed in the bucket. The folder name is the snapshot basename, and every replicated copy gets its own prefix:

```bash
$ DRAPPID=$(kubectl get application bbox -n tpsc14sbusyboxdr --kubeconfig=/root/.kube/config_rhel5 -o=jsonpath='{.metadata.uid}') && echo $DRAPPID
4faa60d0-d6be-4871-960f-b719788a25d6

$ aws s3 ls --no-verify-ssl --endpoint-url http://192.168.0.230 s3://s3lod/bbox_$DRAPPID/replicatedSnapshots/
                           PRE 20250618100500_bbox-sched-k7m2q_27c105b9-f3d9-422c-8415-cb9aae208cbc/
```

## D. More data: the future recovery point

Do this **right after** the `tamu` of section C succeeded (a minute or so after :02 or :07). You are then far from the next :00/:05 snapshot, so the line is certain to be in the next scheduled snapshot and not in the previous one.

Append the line you will want back after the failover, and record the time. The variable `T2` is used later to find the matching snapshot:

```bash
$ kubectl exec -n tpsc14sbusybox $(kubectl get pod -n tpsc14sbusybox -o name) -- sh -c 'echo "bbox test2 - good content to recover ($(date -u +%H:%M:%S) UTC)" >> /data/file.txt'

$ kubectl exec -n tpsc14sbusybox $(kubectl get pod -n tpsc14sbusybox -o name) -- more /data/file.txt
bbox test1 - initial content (10:01:42 UTC)
bbox test2 - good content to recover (10:08:14 UTC)
```

Wait for the next :00/:05. The schedule takes **scheduled snapshot #2**, then wait for the next :02/:07 `tamu`. This is the copy you will promote:

```bash
$ tridentctl-protect get snapshot -n tpsc14sbusybox
+------------------+------+----------------+-----------+-------+-------+
|       NAME       | APP  | RECLAIM POLICY |   STATE   | ERROR |  AGE  |
+------------------+------+----------------+-----------+-------+-------+
| bbox-sched-k7m2q | bbox | Delete         | Completed |       | 9m    |
| bbox-sched-x4p8d | bbox | Delete         | Completed |       | 2m30s |
+------------------+------+----------------+-----------+-------+-------+

$ kubectl get tamu -n tpsc14sbusyboxdr --kubeconfig=/root/.kube/config_rhel5
NAME                        NAMESPACE          STATE       COMPLETIONTIME
amu-a1b2c3d4-tmr-e5f6a7b8   tpsc14sbusyboxdr   Succeeded   5m
amu-b2c3d4e5-tmr-f6a7b8c9   tpsc14sbusyboxdr   Succeeded   20s
```

Leave it in place. The product documentation asks for a schedule with `snapshotRetention` greater than 1 so that older copies survive, which is what the schedule here does.

## E. Remove the data: the damaged copy

Do this again **right after** the `tamu` of the previous step succeeded. The source application is still running. Delete the file and confirm the volume is empty:

```bash
$ kubectl exec -n tpsc14sbusybox $(kubectl get pod -n tpsc14sbusybox -o name) -- rm -f /data/file.txt
$ kubectl exec -n tpsc14sbusybox $(kubectl get pod -n tpsc14sbusybox -o name) -- ls /data
```

Wait for the next :00/:05 snapshot (**scheduled snapshot #3**, the empty volume) and then for the next :02/:07 `tamu`.

Promoting snapshot #2 is an older-snapshot failover only after a **newer** snapshot has been transferred. If you promote while #2 is still the latest transferred copy, you are failing over to the current copy. The replicated-snapshot folder must show three prefixes:

```bash
$ kubectl get tamu -n tpsc14sbusyboxdr --kubeconfig=/root/.kube/config_rhel5
NAME                        NAMESPACE          STATE       COMPLETIONTIME
amu-a1b2c3d4-tmr-e5f6a7b8   tpsc14sbusyboxdr   Succeeded   10m
amu-b2c3d4e5-tmr-f6a7b8c9   tpsc14sbusyboxdr   Succeeded   5m
amu-c3d4e5f6-tmr-a7b8c9d0   tpsc14sbusyboxdr   Succeeded   20s

$ aws s3 ls --no-verify-ssl --endpoint-url http://192.168.0.230 s3://s3lod/bbox_$DRAPPID/replicatedSnapshots/
                           PRE 20250618100500_bbox-sched-k7m2q_27c105b9-f3d9-422c-8415-cb9aae208cbc/
                           PRE 20250618101000_bbox-sched-x4p8d_9ac41e02-6b10-4e77-9d2a-11c0b7e4aa31/
                           PRE 20250618101500_bbox-sched-t9w3c_5d0e8b21-7c34-4f6a-b1e9-3a2f6c8d4e70/
```

Now freeze the situation. Disable the schedule so that no further snapshot is taken or replicated while you prepare the promote, and so that retention cannot rotate the recovery point away:

```bash
$ kubectl patch schedule bbox-sched -n tpsc14sbusybox --type=merge -p '{"spec":{"enabled":false}}'
schedule.protect.trident.netapp.io/bbox-sched patched
```

## F. Find the snapshot that holds both lines and record its basename

`tridentctl-protect get snapshot` lists the snapshot custom resources, but with scheduled snapshots the names tell you nothing. Sort them by creation time and display their archive path:

```bash
$ kubectl get snapshot -n tpsc14sbusybox --sort-by=.metadata.creationTimestamp \
  -o custom-columns=NAME:.metadata.name,CREATED:.metadata.creationTimestamp,STATE:.status.state,ARCHIVE:.status.appArchivePath
NAME               CREATED                STATE       ARCHIVE
bbox-sched-k7m2q   2025-06-18T10:05:00Z   Completed   bbox_7843511e-6665-4e5d-b7c0-6db66531c0ef/snapshots/20250618100500_bbox-sched-k7m2q_27c105b9-f3d9-422c-8415-cb9aae208cbc
bbox-sched-x4p8d   2025-06-18T10:10:00Z   Completed   bbox_7843511e-6665-4e5d-b7c0-6db66531c0ef/snapshots/20250618101000_bbox-sched-x4p8d_9ac41e02-6b10-4e77-9d2a-11c0b7e4aa31
bbox-sched-t9w3c   2025-06-18T10:15:00Z   Completed   bbox_7843511e-6665-4e5d-b7c0-6db66531c0ef/snapshots/20250618101500_bbox-sched-t9w3c_5d0e8b21-7c34-4f6a-b1e9-3a2f6c8d4e70
```

The recovery point is the **first snapshot created after `T2`**, which was recorded after line 2 was written and before the file was removed. Here `T2` was 10:08:15, so that is the 10:10 snapshot (#2). `spec.promotedSnapshot` takes the basename of `status.appArchivePath`, which is the last element of the path. Let `jq` pick it:

```bash
$ SNAP2=$(kubectl get snapshot -n tpsc14sbusybox -o json | jq -r --arg t "$T2" \
  '[.items[] | select(.metadata.creationTimestamp > $t and .status.state == "Completed")]
   | sort_by(.metadata.creationTimestamp) | .[0].status.appArchivePath | split("/") | last')
$ echo $SNAP2
20250618101000_bbox-sched-x4p8d_9ac41e02-6b10-4e77-9d2a-11c0b7e4aa31
```

Check that this basename is one of the three prefixes listed in the replicated-snapshot folder above. It must be, otherwise the relationship has not transferred it and the promote will fail.

If you would rather read the same information from the AppVault, `tridentctl-protect get appvaultcontent --show-paths` prints the archive paths too:

```bash
tridentctl-protect get appvaultcontent ontap-vault --app bbox --show-resources snapshot --show-paths -n trident-protect
```

Use the full basename. The short snapshot name alone is rejected.

## G. Promote the relationship to snapshot #2

On the destination cluster, set `desiredState` to `Promoted` and `promotedSnapshot` to the basename recorded above. The annotation from section C is already present:

```bash
$ kubectl patch amr bboxamr1 -n tpsc14sbusyboxdr --kubeconfig=/root/.kube/config_rhel5 \
  --type=merge -p "{\"spec\":{\"desiredState\":\"Promoted\",\"promotedSnapshot\":\"$SNAP2\"}}"
appmirrorrelationship.protect.trident.netapp.io/bboxamr1 patched

$ tridentctl-protect get amr -n tpsc14sbusyboxdr --context kub2-admin@kub2
+----------+------------+------------------+-----------------+-----------------------+---------------+----------+-------+--------+
|   NAME   | SOURCE APP | SOURCE APP VAULT | DESTINATION APP | DESTINATION APP VAULT | DESIRED STATE |  STATE   | ERROR |  AGE   |
+----------+------------+------------------+-----------------+-----------------------+---------------+----------+-------+--------+
| bboxamr1 | bbox       | ontap-vault      | bbox            | ontap-vault           | Promoted      | Promoted |       | 19m12s |
+----------+------------+------------------+-----------------+-----------------------+---------------+----------+-------+--------+
```

If the state stays on `Promoting`, print the status and read `status.error`:

```bash
kubectl get amr bboxamr1 -n tpsc14sbusyboxdr --kubeconfig=/root/.kube/config_rhel5 -o=jsonpath='{.status}' | jq
```

The usual causes are a missing annotation, a basename that is not the archive path, or a snapshot the relationship has not transferred yet. With a 5-minute mirror, the last one is the most common: check that the `tamu` following the snapshot you want has `Succeeded`.

The application is now running on the destination, from scheduled snapshot #2. The file removed before snapshot #3 is back, including the second line:

```bash
$ kubectl get pod,pvc -n tpsc14sbusyboxdr --kubeconfig=/root/.kube/config_rhel5
NAME                          READY   STATUS    RESTARTS   AGE
pod/busybox-7f96d99bc-4rq5d   1/1     Running   0          40s

NAME                           STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/mydata   Bound    pvc-75c144a7-4661-4972-b243-a85f2200d6b1   1Gi        RWX            sc-nfs         <unset>                 19m

$ kubectl exec -n tpsc14sbusyboxdr --kubeconfig=/root/.kube/config_rhel5 \
  $(kubectl get pod -n tpsc14sbusyboxdr -o name --kubeconfig=/root/.kube/config_rhel5) -- more /data/file.txt
bbox test1 - initial content (10:01:42 UTC)
bbox test2 - good content to recover (10:08:14 UTC)
```

Tadaaa!

The source application keeps running. The Busybox pod on `tpsc14sbusybox` is still up, and its volume still has no `file.txt`. The recovered copy is the one in `tpsc14sbusyboxdr`.

Returning to the original cluster is a **reverse resync**, then a reversal of the replication direction. A normal resync (setting the relationship back to `Established`) discards the failed-over application and returns to the newest source snapshot. [Scenario05](../../Scenario05/3_App_Disaster_Recovery_Plan/) walks through that failback, and the product documentation describes the same sequence after an older-snapshot failover.

## Cleanup

```bash
kubectl delete schedule bbox-sched -n tpsc14sbusybox
kubectl delete amr bboxamr1 -n tpsc14sbusyboxdr --kubeconfig=/root/.kube/config_rhel5
kubectl delete ns tpsc14sbusyboxdr --kubeconfig=/root/.kube/config_rhel5
kubectl delete ns tpsc14sbusybox
```
