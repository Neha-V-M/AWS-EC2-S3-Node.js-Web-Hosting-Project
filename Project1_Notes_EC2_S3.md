# Project 1 Notes — AWS EC2 + S3 Node.js App

Completed in ~3 hours.

## 1. VPC Setup
- Created VPC with CIDR `10.0.0.0/16`
- One public subnet: `10.0.1.0/24`
- **Had to manually enable** "Auto-assign public IPv4 address" on the subnet — not on by default
- Attached an Internet Gateway to the VPC
- Route table for the subnet: `0.0.0.0/0` → Internet Gateway

## 2. IAM Role (for Systems Manager access)
- Created IAM role, trusted entity = EC2
- Attached policy: `AmazonSSMManagedInstanceCore`
- **Mistake caught later:** this role only allows SSM connectivity — does NOT include S3 permissions. Had to go back and add `AmazonS3ReadOnlyAccess` to the same role once I needed to pull the app zip from S3.
- **Important lesson (timing):** attaching/changing an IAM role on an EC2 instance *after* it's already running does not take effect immediately — Connect → Session Manager stayed greyed out until I stopped and started the instance. Best practice: attach the correct IAM role **before/during launch**, not after — avoids this entirely.
  - This stop/start workaround is fine for a single dev/test instance, but NOT standard production practice — production sets the role correctly in the launch template from the start, or updates permissions on an existing role (which *does* apply live, no restart needed — it's specifically attaching a role to an instance with none, or swapping roles, that needs the fresh boot).

## 3. Launch EC2 Instance
- AMI: Ubuntu (matched project's requirement)
- Instance type: t3.micro
- Attached the IAM role under "IAM instance profile"
- Security group:
  - Kept default SSH (port 22, source Anywhere) — even though I ended up using Session Manager, not SSH directly
  - **Added HTTP rule** (Type: HTTP → auto-fills port 80, Source: Anywhere) — needed since app.js was set to run on port 80
  - **Confusion:** the EC2 wizard's "Allow HTTP traffic" checkbox only opens port 80. If an app runs on a different port (e.g. 3000), that checkbox does nothing — need a custom TCP rule instead, matching the app's actual port.

## 4. Connect via Session Manager
- EC2 console → instance → Connect → Session Manager tab → Connect
- Opens a browser-based terminal, no key pairs needed
- **Confusion:** copy-paste from outside the terminal (e.g. pasting a URL from another tab) doesn't work with normal Ctrl+V.
  - Fix: `Ctrl+Shift+V` to paste, `Ctrl+Shift+C` to copy
  - Inside `nano` specifically, `Ctrl+U` is labeled "Paste" but that's ONLY for nano's own internal cut buffer (from Ctrl+K cutting text within nano) — it has no access to the browser/system clipboard, hence the "Cutbuffer is empty" message when tried.

## 5. Install Node.js, npm
```
sudo apt update
sudo apt upgrade -y
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs
node -v
npm -v
```
- npm comes bundled with Node — no separate install needed.

## 6. Getting the app onto the instance
- AWS CLI was **not pre-installed** on the Ubuntu instance (`aws: not found` the first time). Had to install it manually:
```
sudo apt install -y unzip curl
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
aws --version
```
- **Mistake:** first tried running curl from a folder without write permission → got "Permission denied" writing the zip. Fixed by running everything from the home directory (`cd ~`) instead.
- Downloaded the app zip from S3 (after adding S3 permission to the IAM role):
```
aws s3 cp s3://your-bucket-name/app/yourfile.zip .
```
- Extracted it:
```
unzip yourfile.zip
```
- **Confusion:** the extracted folder appeared automatically — `ls` after unzip showed a new folder alongside the original zip. Had to `cd` into that new folder before running anything else.
- **No `package.json` came in the zip**, even though `app.js` needed Express (`require('express')` at the top). Had to manually set that up:
```
npm init -y
npm install express
```

## 7. S3 Bucket for images
- Created a separate bucket for images (didn't reuse the Elastic Beanstalk auto-created bucket that showed up unexpectedly in the console — that one was unrelated, created automatically by AWS, left untouched)
- **Unchecked "Block all public access"** at bucket creation — required for public image URLs
- Uploaded 3+ images into an `images/` folder inside the bucket
- Added a bucket policy scoped to just that folder for public read access:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadForImages",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::your-bucket-name/images/*"
    }
  ]
}
```
(Permissions tab → Bucket Policy → Edit → paste → Save)

## 8. Editing completion.html
- Used `nano completion.html` to edit directly in the terminal
- Replaced `[Your Name]` with actual name
- Replaced each `S3IMAGESURL` inside the three `<img src="">` tags with the actual public Object URLs from S3
- Save: `Ctrl+O` (letter O, not zero) → Enter → `Ctrl+X` to exit
- **Mistake:** forgot the `.s3` in the URL domain (wrote something like `bucket-name.region.amazonaws.com` instead of the correct `bucket-name.s3.region.amazonaws.com`). This caused all 3 images to show as broken/missing even though everything else (bucket policy, public access, app code) was correct.
  - **How I found it:** tested one image URL directly in a new browser tab first (loaded fine) → then compared that working URL character-by-character against what was in completion.html → spotted the missing `.s3`.
  - **Lesson:** when an image loads fine standalone but not on the page, the bug is almost always in how the URL was typed/pasted into the HTML, not in AWS permissions.

## 9. Running the app
```
sudo node app.js
```
- Needed `sudo` specifically because the app listens on port 80 — ports below 1024 require root privileges to bind.
- **Confusion:** if the app is run in the foreground like this and the terminal session closes, the app stops. For anything that needs to survive a closed session:
```
sudo nohup node app.js &
```
- **Confusion:** editing completion.html while the app is already running does NOT auto-update what's served — Node loads the file into memory at startup. Had to `Ctrl+C` to stop the running app, then restart with `sudo node app.js` for edits to actually show up.
- **Confusion:** after fixing the file, browser sometimes still showed the old broken images due to caching. Fix: hard refresh (`Ctrl+Shift+R`) instead of a normal refresh, or check via "View Page Source" to confirm what the server is actually sending.

## 10. Verifying
- Opened `http://<instance-public-ip>` (no port number needed since app runs on port 80)
- **Confusion:** the public IP changes every time the instance is stopped and started (unless an Elastic IP is attached) — had to recheck the current IP in the console after the stop/start done for the IAM role fix.
- Took required screenshots: `node -v` / `npm -v` output, and the working homepage.

## General lessons to carry into future projects
- Always attach IAM roles at launch time, not after — saves a stop/start cycle.
- Check "Block Public Access" settings explicitly whenever a project needs public S3 content — it's on by default now.
- Test S3 URLs directly in a browser tab before assuming the app/page is broken — isolates AWS-side issues from HTML/code issues.
- Editing a running app's files needs a restart to take effect; browsers can also cache old broken results — hard refresh when verifying a fix.
- Security group rules must match the app's *actual* listening port, not just "HTTP" by default (that's specifically port 80).
