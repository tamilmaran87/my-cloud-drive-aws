# My Cloud Drive — AWS Project

A personal cloud storage web app built entirely on AWS Free Tier.

## What it does
- Upload photos, videos, documents from browser directly to S3
- Uses pre-signed URLs for secure direct uploads
- No server required — fully serverless

## AWS Services Used
- **S3** — static website hosting + file storage
- **Lambda** — generates pre-signed upload URLs
- **Function URL** — connects frontend to Lambda
- **IAM** — least privilege role for Lambda

## Live Demo
http://my-personal-drive-storage.s3-website.eu-north-1.amazonaws.com

## Architecture
Browser → Lambda Function URL → S3 Pre-signed URL → S3 Bucket
