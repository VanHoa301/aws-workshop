---
title: "Building an AWS File Upload Service with Presigned URLs"
date: 2026-07-16
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

## What I learned from exploring a serverless architecture

While learning about AWS, I realized that a file upload system does not have to be an API that receives every file and then stores it in Amazon S3. Routing all file data through the backend creates unnecessary work, especially as file sizes and user traffic grow.

AWS offers a more efficient approach by combining **Presigned URLs** with serverless services.

![AWS file upload architecture using a Presigned URL](/images/3-BlogsPosted/blog3-presigned-url-architecture.svg)

## 1. Files do not have to pass through the backend

The backend only needs to authenticate the user and generate a Presigned URL. Once the client receives this URL, it uploads the file directly to Amazon S3.

This reduces backend load while taking advantage of Amazon S3's scalability.

## 2. How API Gateway, Lambda, and Amazon S3 work together

The architecture combines several familiar AWS services:

- **Amazon API Gateway** receives the request from the client.
- **AWS Lambda** authenticates the user and generates a Presigned URL.
- **Amazon S3** stores the uploaded file.
- **AWS IAM** controls access between services.

Lambda does not process the file data. It only grants temporary upload access, which allows the API to respond faster and reduces processing costs.

## 3. A successful upload is not the end

After a file is stored in Amazon S3, S3 Event Notifications or Amazon EventBridge can invoke another Lambda function to:

- Resize images.
- Scan files for malware.
- Save file metadata to a database.
- Notify the user.

Separating the upload from post-upload processing makes each stage independent and easier to scale.

## 4. A practical serverless architecture

Each service has a focused responsibility: API Gateway receives requests, Lambda handles business logic, Amazon S3 stores data, and EventBridge supports event-driven processing after an upload.

Together, these services create a scalable architecture without requiring server management.

## What I learned

System optimization is not only about choosing more powerful infrastructure; it also starts with sound architecture. Presigned URLs keep file data away from the backend and use Amazon S3's scalability directly. An event-driven design also makes it easy to add image processing, malware scanning, metadata storage, or notifications without delaying the user's upload experience.

## Conclusion

This is more than a file upload solution. It is a useful example of how AWS designs serverless systems by dividing responsibilities among specialized services to create a flexible, scalable, and cost-efficient architecture.

If you are learning about Amazon S3 or building a file upload feature on AWS, this architecture is well worth exploring.

**Reference:** [Uploading to Amazon S3 directly from a web or mobile application](https://aws.amazon.com/blogs/compute/uploading-to-amazon-s3-directly-from-a-web-or-mobile-application/)
