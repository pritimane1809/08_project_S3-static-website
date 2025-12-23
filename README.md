🌐 Host a Static Website on AWS S3 + CloudFront
📌 Project Overview

This project demonstrates how to host a static website using AWS S3 and deliver it globally with Amazon CloudFront for high availability, low latency, and secure access.

The website content (HTML, CSS, images) is stored in an S3 bucket and distributed via CloudFront CDN.

🏗️ Architecture Overview
User Browser
     |
     v
CloudFront (CDN)
     |
     v
Amazon S3 (Static Website Files)

🧰 Services Used

Amazon S3 – Static website hosting

Amazon CloudFront – Content Delivery Network (CDN)

📁 Project Structure
static-website/
│── index.html
│── error.html

🚀 Step-by-Step Implementation
1️⃣ Create S3 Bucket

Create a unique S3 bucket

Disable Block Public Access

Enable Static Website Hosting

Set:

Index document: index.html

Error document: error.html

2️⃣ Upload Website Files

Upload all static files:

index.html

error.html


3️⃣ Configure Bucket Policy

Allow public read access

4️⃣ Create CloudFront Distribution

Origin: S3 bucket

Viewer Protocol Policy: Redirect HTTP to HTTPS

Default Root Object: index.html

Enable caching for performance

5️⃣ Access Website

Use CloudFront Distribution Domain Name

🔍 How to Verify

Open CloudFront URL in browser

Test from different locations

Check S3 access logs (optional)
