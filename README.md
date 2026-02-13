<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Multi-Cloud Data Transfer with AWS and GCP

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-multicloud-storage)

**Author:** siddharthpk nextwork  
**Email:** siddharthpknextwork@gmail.com

---

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-multicloud-storage_s5k4l5m6)

---

## Introducing Today's Project!

In this project, I will demonstrate my ability to set up and manage data transfer between different cloud providers, specifically AWS S3 and GCP Cloud Storage. I'll show how to configure cross-cloud authentication using IAM roles and utilize GCP's Storage Transfer Service for both batch and selective data transfers. I'm doing this project to learn the practical aspects of multi-cloud architecture, enhance my skills in cloud storage solutions, and understand the intricacies of secure data movement between AWS and GCP. This will deepen my understanding of cloud interoperability and build upon my previous experience with cloud infrastructure.

### Tools and concepts

Services I used were: AWS S3, GCP Cloud Storage, AWS IAM, GCP Storage Transfer Service. Key concepts I learnt include: setting up multi-cloud storage buckets, securing cross-cloud authentication with IAM roles, performing batch data transfers, and implementing selective data transfers using manifest files.

### Project reflection

This project took me approximately 1.5 hours. The most challenging part was setting up the correct IAM roles and trust policies in AWS to grant GCP's Storage Transfer Service secure access to my S3 bucket. It was most rewarding to successfully verify the data transfer in the GCP Cloud Storage bucket and then implement the selective transfer using a manifest file in the Secret Mission.

---

## Setting up Data in S3

I started this project by setting up an S3 bucket in AWS because it will serve as the source for our data transfer to GCP Cloud Storage. I uploaded files to this bucket to prepare the data for the multi-cloud transfer.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-multicloud-storage_s1g7h8j9)

---

## Setting up GCP

---

## Storage Transfer

Data transfers are important for data backup, disaster recovery, and enabling analytics across different platforms. Using multiple cloud providers for the transfer has benefits such as higher reliability, ensuring data availability even if one provider experiences an outage; more flexibility, allowing us to leverage the unique strengths of each cloud for different services; and potential cost savings by optimizing storage and transfer costs across platforms.

The transfer is set up using Storage Transfer Service, which is a Google Cloud service designed for transferring data in and out of GCP Cloud Storage. We need this service because cloud providers don't offer native ways to connect to their competitors, and it handles authentication, starts and stops the transfer, and ensures data transfers correctly. Without it, we'd need to build our own transfer system, which would be slow, expensive, and prone to errors.

The transfer is set up using Storage Transfer Service, which is a Google Cloud service designed for transferring data in and out of GCP Cloud Storage. We need this service because cloud providers don't offer native ways to connect to their competitors. It handles authentication, starts and stops the transfer, and ensures data transfers correctly. Without it, we'd need to build our own transfer system, which would be slow, expensive, and prone to errors.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-multicloud-storage_s3k2l3m4)

---

## Granting GCP Access to AWS

To connect AWS and GCP, I'm using identity federation, which works by creating a secure trust relationship between the two cloud providers. This allows GCP to temporarily get access to AWS resources. This is more secure than other methods because AWS grants GCP short-lived credentials (15-60 minutes) for each session, which automatically expire after use, rather than relying on permanent access keys.

I created a custom IAM role for GCP's Storage Transfer Service because it grants the necessary permissions for GCP to securely access my S3 bucket in AWS, ensuring only the Storage Transfer Service can assume this role.

Within the IAM role, I needed to write a custom trust policy because it ensures that only GCP's Storage Transfer Service can assume this role. The policy identifies GCS based on a subject ID, which is a unique identifier for the service account associated with my GCP project's Storage Transfer Service. This is essential for AWS to verify the data transfer request is from my specific GCP project.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-multicloud-storage_s4k3l4m5)

---

## Transferring from S3 to GCS!

To set up my destination GCS bucket, I needed to set up its region, which means choosing a specific geographical location like Asia South-1 where my data will be physically stored. This choice impacts cost, data residency, and can improve transfer speeds if it's close to my S3 bucket. I also needed to set its storage class, which defines how my data is stored, accessed, and priced, allowing me to optimize for factors like access frequency and cost.

I verified my data transfer was successful by monitoring the job's operation status in GCP Storage Transfer Service until it showed Success, then navigating to my GCP Cloud Storage bucket and confirming that all the files from my S3 bucket were listed there.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-multicloud-storage_s5k4l5m6)

---

## Transfer with a Manifest

In this project extension, I will create a manifest file to selectively transfer specific files between AWS S3 and GCP Cloud Storage. A manifest file works by providing a list of exact paths to the specific objects I want to transfer, allowing for targeted data migration instead of transferring all files from the source bucket. I will then configure the Storage Transfer Service to use this manifest for a precise transfer.

I verified my data transfer was successful by monitoring the job's operation status in GCP Storage Transfer Service until it showed Success, then navigating to my GCP Cloud Storage bucket and confirming that all the files from my S3 bucket were listed there.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-multicloud-storage_rththrthrth)

---

## Trial, Error, Success

---

---
