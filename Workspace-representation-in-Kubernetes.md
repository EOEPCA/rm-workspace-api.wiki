# Bucket claim

To state the need for the creation of a bucket e.g. with name "rm-user-john" the following Kubernetes CRD must be created in the cluster

assumptions: 
- workspace-api is deployed in namespace `rm`
- each user should get resources provisioned in his own namespace `rm-user-<username>` (note: using separate namespaces is not mandatory but helps to keep cluster organized)
- secret should be created in user namespace

```
apiVersion: epca.eo/v1alpha1
kind: Bucket
metadata:
  name: bucket
  namespace: rm
spec:
  bucketName: rm-user-john
  secretName: bucket
  secretNamespace: rm-user-john
```