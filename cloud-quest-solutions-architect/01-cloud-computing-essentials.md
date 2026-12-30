# 01 - Cloud Computing Essentials

**Services used:** Amazon S3
**Region:** us-east-1

## Problem
The web team wanted a more reliable way to serve their beach wave conditions page.

## Solution
Hosted the page as a static website on Amazon S3, so there is no web server to manage.

## Steps
1. Used the website files in the S3 bucket.
2. Renamed one of the files for the website setup.
3. Enabled static website hosting on the bucket.
4. Used a bucket policy to control access to the files.
5. Tested the page using the S3 website endpoint.

## Result
<img width="800" alt="Beach wave conditions website" src="https://github.com/user-attachments/assets/9cc9f489-b89d-4a06-834b-1bc38c494a1d" />

## What I learned
- S3 can host a static website without a server.
- A bucket policy controls who can access the files in a bucket.
- The S3 website endpoint supports only HTTP, which is why the browser shows "Not secure".

## Possible improvement
Put CloudFront in front of the bucket to add HTTPS and caching.
