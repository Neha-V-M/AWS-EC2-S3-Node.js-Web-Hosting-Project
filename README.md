# AWS-EC2-S3-Node.js-Web-Hosting-Project
A hands-on cloud project deploying a Node.js/Express application on Amazon EC2, with an image gallery served from Amazon S3. Built as part of a self-directed AWS training path.

**Overview**

This project sets up:

A custom VPC with a public subnet, internet gateway, and routing configured from scratch
An IAM role scoped to allow secure, key-free access via AWS Systems Manager
An EC2 instance (Ubuntu) running a Node.js/Express server on port 80
An S3 bucket hosting publicly accessible images, pulled into the app's gallery via a scoped bucket policy

![Architecture diagram](./screenshots/architecture.png)

The result is a live webpage showing a personalized completion message and a scrolling image gallery sourced from S3.

Tech Stack
AWS EC2 — compute (Ubuntu, t3.micro)
AWS S3 — object storage for images and app package
AWS IAM — role-based access (SSM + scoped S3 read)
AWS VPC — custom networking (public subnet, internet gateway, routing)
AWS Systems Manager (Session Manager) — key-free instance access
Node.js / Express — application server
AWS CLI — used on the instance to pull files from S3
Setup Steps (Summary)
Created a custom VPC (10.0.0.0/16) with one public subnet (10.0.1.0/24), an internet gateway, and a route table sending 0.0.0.0/0 traffic to it.
Created an IAM role with AmazonSSMManagedInstanceCore (later extended with S3 read access) and attached it at instance launch.
Launched an EC2 (Ubuntu) instance inside the VPC, with a security group allowing inbound HTTP (port 80).
Connected via Systems Manager Session Manager — no SSH keys required.
Installed Node.js, npm, and the AWS CLI on the instance.
Uploaded the app package and images to S3; downloaded the app package onto the instance via aws s3 cp.
Installed dependencies (Express) via npm.
Set the S3 bucket's public access and added a bucket policy scoping public read access to the images/ folder only.
Edited completion.html to include the personalized message and the public S3 image URLs.
Ran the app with sudo node app.js (root required for binding to port 80) and verified it in the browser via the instance's public IP.

Challenges & Debugging :

This project involved genuine hands-on debugging, not just following steps:

IAM role timing: attaching an IAM role to an already-running EC2 instance doesn't take effect immediately — Session Manager access only appeared after a stop/start cycle. Learned to attach IAM roles at launch time going forward.
Missing AWS CLI: the CLI isn't pre-installed on Ubuntu — had to install it manually, and hit a permissions error on the first attempt (wrong working directory), fixed by installing from the home directory.
No package.json in the provided app bundle: had to manually run npm init -y and npm install express after discovering app.js required Express but no dependency manifest was included.
S3 public access: images stayed inaccessible until both "Block Public Access" was disabled at the bucket level and a bucket policy was added scoping public GetObject access to the images/ path.
The bug: all three images showed as broken despite correct bucket policy and public access settings. Root cause was a malformed S3 URL in completion.html — missing the .s3 segment in the domain (e.g. bucket.region.amazonaws.com instead of the correct bucket.s3.region.amazonaws.com). Found by testing one image URL directly in a browser tab (which worked), then comparing it character-by-character against what was in the HTML file.
Stale content while debugging: editing completion.html while the Node process was still running didn't update what was served — required stopping (Ctrl+C) and restarting the app. Browser caching also masked fixes until a hard refresh (Ctrl+Shift+R) was used.



![Node and npm version check](./screenshots/node-version.png)
![Working app homepage](./screenshots/homepage1.png)
![Working app homepage](./screenshots/homepage2.png)
