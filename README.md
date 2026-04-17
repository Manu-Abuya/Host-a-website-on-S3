<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Host a Website on Amazon S3

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-host-a-website-on-s3)

**Author:** Manu Abuya Ochieng  
**Email:** abuyamanu0@gmail.com

---

![Image](http://learn.nextwork.org/lighthearted_rose_trusty_tiger_melon/uploads/aws-host-a-website-on-s3_5d4474f9)

---

## Introducing Today's Project!

### Project overview

In this project, we will demonstrate how to use S3 to host a static website. We are doing this project to learn about AWS and cloud services and how they can be used to store objects in the cloud and even host websites.

### Tools and concepts

In this project, I used Amazon S3 as the main service. I learned key concepts such as creating and managing S3 buckets, uploading and organizing website files, enabling static website hosting, configuring access permissions using ACLs, and making content publicly accessible. I also gained a better understanding of how cloud storage can be used to host websites.

### Time, challenges, and wins

It took me around 45 minutes to complete this project, as it involved creating the S3 bucket, uploading website files, configuring static hosting, and adjusting permissions.

---

## How I Set Up an S3 Bucket

### What I did in this step

In this step, I will open Amazon S3 and create a bucket to store my website files. This is important because the S3 bucket will serve as the foundation for hosting my static website and making it accessible on the internet.

### How long it took to create the bucket

It took only a few seconds to create the S3 bucket, demonstrating how quickly AWS can provision cloud resources.

### Region selection

I selected the eu-north-1 (Stockholm) region because it is geographically closer compared to some other regions, which can help reduce latency and improve performance. Additionally, selecting a region ensures that my data is stored in a specific location for better availability and management.

### Understanding bucket name uniqueness

S3 buckets must be globally unique, meaning no two buckets can share the same name across all AWS accounts worldwide. This is important because each bucket is mapped to a unique URL on the internet, ensuring there are no conflicts when accessing resources.

![Image](http://learn.nextwork.org/lighthearted_rose_trusty_tiger_melon/uploads/aws-host-a-website-on-s3_ba6d42ad)

---

## Upload Website Files to S3

### What I did in this step

In this step, I will download the website files and upload them to my S3 bucket because they contain the structure and visual content of my website. These files will later be used to serve the website when static hosting is enabled.

### Files I uploaded

I uploaded two files to my S3 bucket: the index.html file, which defines the layout and structure of the website, and an unzipped folder containing image assets, which are used to display visuals on the website.

### How the files work together

The two files are connected because the HTML file structures the website and includes references to the images stored in the folder. The image files provide the visual elements, so both are necessary for the website to function and display properly.

![Image](http://learn.nextwork.org/lighthearted_rose_trusty_tiger_melon/uploads/aws-host-a-website-on-s3_a265af88)

---

## Static Website Hosting on S3

### What I did in this step

In this step, I will configure my S3 bucket for static website hosting and use the provided endpoint URL to access the site. This is important because it makes my website publicly available on the internet.

### Understanding website hosting

Website hosting is the process of storing website files on a server and making them available online so that users can access the website through a web browser using a public URL.

### How I enabled website hosting

I enabled website hosting by accessing the Properties tab of my S3 bucket and configuring the Static website hosting settings. I selected “Enable,” chose the option to host a static website, specified index.html as the index document, and saved the changes to generate a public website endpoint.

### Access Control Lists (ACLs)

An Access Control List (ACL) is a permission system used in Amazon S3 to control who can read or write objects within a bucket. In this project, I enabled ACLs to manage access to my website files and allow them to be publicly viewed on the internet.

![Image](http://learn.nextwork.org/lighthearted_rose_trusty_tiger_melon/uploads/aws-host-a-website-on-s3_c22c54c0)

---

## Bucket Endpoints

### Understanding bucket endpoint URLs

A bucket website endpoint URL is a public URL created by Amazon S3 when static website hosting is enabled. It allows users to access and view the website files stored in the bucket through a web browser.

### What I saw when I tested the endpoint

When I visited the bucket endpoint URL, I encountered an access denied error. This was because the website files in the S3 bucket were still private and required public permissions to be viewed.

![Image](http://learn.nextwork.org/lighthearted_rose_trusty_tiger_melon/uploads/aws-host-a-website-on-s3_22ce4daf)

---

## Success!

### What I did in this step

In this step, I will modify the access permissions of my S3 bucket objects to make them public. This is necessary so that users can access and view my website when they visit the S3 website endpoint.

### How I resolved the 403 error

I resolved the 403 Forbidden error by modifying the access control settings of the objects in my S3 bucket and granting public read permissions using ACLs. This allowed the website files to be accessible to anyone on the internet.

![Image](http://learn.nextwork.org/lighthearted_rose_trusty_tiger_melon/uploads/aws-host-a-website-on-s3_5d4474f9)

---

## Bucket Policies

### What I did in this extension

In this secret mission, I will implement a bucket policy to control access to my index.html file by preventing deletion actions. I will test the policy to verify that it enforces the intended restrictions and document the process to demonstrate my understanding of access control in AWS.

### Understanding bucket policies

A bucket policy is a JSON document used in Amazon S3 to manage permissions at the bucket level. It defines who can access the bucket and what actions they are allowed or denied, such as viewing or deleting files.

![Image](http://learn.nextwork.org/lighthearted_rose_trusty_tiger_melon/uploads/aws-host-a-website-on-s3_sm2sm2sm)

### What my bucket policy does

My bucket policy is designed to protect the index.html file by explicitly denying the s3:DeleteObject action for all users. This ensures that the file remains secure and cannot be deleted, helping maintain the availability of the hosted website.

---

---
