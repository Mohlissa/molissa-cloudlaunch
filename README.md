# CloudLaunch Assessment – AltSchool of Cloud Engineering

## Overview

MolissaLaunch is a lightweight platform that hosts a static company website and manages private/internal files. This project demonstrates AWS core service usage, including S3, IAM, and VPCs, with strict access controls.

---

## Task 1: Static Website Hosting + IAM

### S3 Buckets Created

1. **molissalaunch-site-bucket**

   - Purpose: Hosts a simple static website.
   - Public access: Enabled (read-only for anonymous users)
   - Access: IAM user can ListBucket only.
   - URL: [http://molissalaunch-site-bucket.s3-website-eu-west-1.amazonaws.com](http://molissalaunch-site-bucket.s3-website-eu-west-1.amazonaws.com)
   - Also set up CloudFront integration (HTTPS + caching)

2. **molissalaunch-private-bucket**

   - Purpose: Stores private files.
   - Access: IAM user `molissalaunch-user` can GetObject and PutObject only.
   - Public access: Blocked.

3. **molissalaunch-visible-only-bucket**
   - Purpose: Bucket visible to the IAM user but contents are not accessible.
   - Access: IAM user can ListBucket only.
   - Public access: Blocked.

### IAM User

- **User:** `molissalaunch-user`
- **Console access:** Enabled (password reset required on first login)
- **Custom Policy JSON:**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListAllBuckets",
      "Effect": "Allow",
      "Action": "s3:ListAllMyBuckets",
      "Resource": "*"
    },
    {
      "Sid": "SiteBucketAccess",
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": "arn:aws:s3:::cloudlaunch-site-bucket"
    },
    {
      "Sid": "SiteBucketReadObjects",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::cloudlaunch-site-bucket/*"
    },
    {
      "Sid": "PrivateBucketAccess",
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": "arn:aws:s3:::cloudlaunch-private-bucket"
    },
    {
      "Sid": "PrivateBucketReadWrite",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::cloudlaunch-private-bucket/*"
    },
    {
      "Sid": "VisibleBucketListOnly",
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": "arn:aws:s3:::cloudlaunch-visible-only-bucket"
    },
    {
      "Sid": "VPCReadOnly",
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeVpcs",
        "ec2:DescribeSubnets",
        "ec2:DescribeRouteTables",
        "ec2:DescribeInternetGateways",
        "ec2:DescribeSecurityGroups"
      ],
      "Resource": "*"
    }
  ]
}
```
