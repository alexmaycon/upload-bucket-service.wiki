As of v0.0.2-alpha you can configure multiple buckets in the service and they can even be created automatically if they don't exist.

See the example below and make the changes to your needs.

## application.properties

```
service.cron=0 0/30 * * * ?                             # Run every 30 minutes
service.oci.bucket=teste                                # Bucket name
service.folders[0].directory=C:/temp                    # Use global bucket -> service.oci.bucket
service.folders[1].directory=C:/temp2                   # Use directory bucket
service.folders[1].oci.bucket=teste2                    # Specific bucket for C:/temp2 folder
service.folders[1].oci.createBucketIfNotExists=true     # Create bucket with not exists (MANAGE bucket permission required on OCI policy)
```