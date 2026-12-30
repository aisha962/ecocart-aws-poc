# EcoCart — E-Commerce Storefront Proof of Concept on AWS

## Overview
EcoCart is a proof of concept (PoC) for a scalable, globally accessible e-commerce
storefront, built for a fictional eco-friendly products startup as part of the
IU course DLBPAWSCLES (Project AWS: Cloud Essentials), Task 1.

The storefront is a static website that displays a product catalogue of seven
eco-friendly items. It is hosted on Amazon S3 static website hosting, chosen to
keep operating cost and maintenance effort near zero for a small team with
limited cloud experience.

## Live demo
http://ecocart-aisha-2026.s3-website.eu-north-1.amazonaws.com

Note: the S3 website endpoint serves content over HTTP only. HTTPS requires
Amazon CloudFront, which is identified as the production enhancement.

## AWS services used
| Service          | Purpose                                             |
|------------------|-----------------------------------------------------|
| Amazon S3        | Hosts the static website files (HTML/CSS)           |
| AWS IAM          | Controls access to AWS resources (least privilege)  |
| Amazon CloudWatch| Provides built-in storage/request metrics for S3    |
| AWS Budgets      | Monitors spend and sends a cost alert               |

Region: Europe (Stockholm) eu-north-1
Cost during the PoC: $0.00 (covered by free tier / $120 promotional credits)

## Project files
- index.html   — the complete storefront page (HTML + inline CSS)

## How to reproduce the deployment
Prerequisites: an AWS account and the index.html file.

1. Create the bucket
   - Open the Amazon S3 console in the eu-north-1 region.
   - Create a general-purpose bucket with a globally unique name
     (this project used: ecocart-aisha-2026).

2. Allow public access
   - In the bucket's Permissions tab, turn OFF "Block all public access"
     and confirm the acknowledgement.

3. Upload the website file
   - In the Objects tab, upload index.html to the bucket.

4. Enable static website hosting
   - In the Properties tab, open "Static website hosting" and Edit.
   - Enable it, choose "Host a static website", set the index document to
     index.html, and save.
   - Copy the "Bucket website endpoint" URL that appears.

5. Add a public-read bucket policy
   - In the Permissions tab, edit the Bucket policy and apply the policy below,
     replacing the bucket name if different.

6. Verify
   - Open the website endpoint URL in a browser (use http://, not https://).
   - The EcoCart storefront with seven products should load.

## Bucket policy (public read access)
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadForWebsite",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::ecocart-aisha-2026/*"
    }
  ]
}
