## Updating our CDN

Start by checking out (or updating) a local copy of our CDN Git project (find "cdn-platform-assets" amongst our private repositories).

1. make desired additions / removals

2. add, commit, etc

3. `git push`

Now the Git project for the CDN is up to date.

4. SSH to EC2 instance that we use for synchronising our CDN (both the S3 Bucket and the EC2 are found in us-east-1)

5. `cd ~/cdn-platform-assets`

6. `git pull`

- double-check that Git pulls down just the files you expect

7. `cdn-sync -n go` to do a dummy-run (read, no writes)

- run this over and over until it finishes without errors

- double-check that a real run will strictly change the files you expect

8. `cdn-sync go` to do the real run (reads and writes)

- run this over and over until it finishes without errors

- double-check that changes are restricted to the files you expect

Now the CDN is up to date, and the new files are public.


The above process uses [cdn-sync](https://github.com/jokeyrhyme/cdn-sync) in order to compare the local copy to the AWS S3 Bucket, audit differences, simulate and perform synchronisation.