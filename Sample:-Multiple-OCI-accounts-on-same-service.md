You can configure multiple OCI accounts in upload-bucket-service. 

The requirements are:

- use the same ".oci" file
- have a single session [DEFAULT]

```properties
[DEFAULT]
user=lll
fingerprint=lll
tenancy=lll
region=yyy
key_file=xxx

[ANOTHER_OCI_ACCOUNT]
user=lll
fingerprint=lll
tenancy=lll
region=yyy
key_file=xxx
```

Once this is done, just configure the respective profile that you will use in the `application.properties` file:

```properties
service.oci.profile=DEFAULT
service.oci.bucket=bucket1
service.folders[1].oci.directory=/home/test/b1
service.folders[2].oci.directory=/home/test/b2
service.folders[2].oci.profile=ANOTHER_OCI_ACCOUNT
service.folders[2].oci.bucket=bucket2
```

Or:

```properties
service.oci.profile=ANOTHER_OCI_ACCOUNT
service.oci.bucket=bucket1
service.folders[1].oci.directory=/home/test/b1
service.folders[2].oci.directory=/home/test/b2
service.folders[2].oci.profile=DEFAULT
service.folders[2].oci.bucket=bucket2
```

All done!