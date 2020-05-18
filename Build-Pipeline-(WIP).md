
This document walks through the current build pipeline and how to make the best use of the system.


## Results

If everything is working build process will result in many finalized things being uploaded to S3

To access these you must make them available to the public, the best way to do this is to
create a temporary link that can be shared so that people can download them.

```sh
aws s3 presign s3://s3://refraction-networking/refraction-networking/gotapdance/$BRANCH/$FNAME --expires-in 604800
```

To optimize this the `presign.sh` script creates links for all files in a given branch. You will need keys valid for the refraction-networking s3 bucket to make this work. 