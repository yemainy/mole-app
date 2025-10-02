The objective of this task is to deploy a static HTML website on a single EC2 instance within the default AWS VPC. The deployment will be done using EC2 user data or powershell during launch, and hosted using Apache. Two versions are required — one using S3 and one using GitHub as the source of the website files.

Web content to use:
📦 https://aosnote-assignments.s3.amazonaws.com/assignment-1/mole.zip

Task 1: Host HTML Website Using Web Files from S3

Download mole.zip from the source link:
https://aosnote-assignments.s3.amazonaws.com/assignment-1/mole.zip

Upload mole.zip or its extracted contents to a private or public S3 bucket.

Create a script that:

Updates the EC2 instance.

Installs required packages.

Downloads the website files from the S3 bucket.

Unzips and moves them to the Apache web root (/var/www/html).

Starts and enables the Apache server.

Add this script into EC2 user data  or powershell to automate deployment at instance launch.

script to download webfiles from s3

#!/bin/bash
sudo su
yum update -y
yum install -y httpd
cd /var/www/html
aws s3 cp s3://mole-app/mole.zip .
unzip mole.zip
rm -rf mole.zip
cp -r /var/www/html/mole/* /var/www/html
rm -rf mole
systemctl enable httpd
systemctl start httpd

Task 2: Host HTML Website Using Web Files from GitHub

Download mole.zip from:
https://aosnote-assignments.s3.amazonaws.com/assignment-1/mole.zip

Upload mole.zip or its extracted contents to a public GitHub repository.

Create a script that:

Installs necessary packages.

Downloads the website files from GitHub (the zip file with wget).

Extracts content.

Moves the web files to /var/www/html.

Starts and enables Apache.

Add this script into EC2 user data or powershell to host the HTML website automatically at launch.

script to download webfiles from github

#!/bin/bash
sudo su
yum update -y
yum install -y httpd wget unzip
cd /var/www/html
wget https://github.com/yemainy/mole-app/archive/refs/heads/main.zip   -O mole-app.zip
unzip mole-app.zip
cd mole-app-main
unzip mole.zip
cp -r mole/* /var/www/html/
cd /var/www/html
rm -rf mole-app.zip mole-app-main mole.zip
systemctl enable httpd
systemctl start httpd

or

#!/bin/bash
sudo su
yum update -y
yum install -y httpd wget unzip
cd /var/www/html
wget https://github.com/yemainy/mole-app/archive/refs/heads/main.zip  
unzip main.zip
cd mole-app-main
unzip mole.zip
cp -r mole/* /var/www/html/
cd /var/www/html
rm -rf main.zip mole-app-main mole.zip
systemctl enable httpd
systemctl start httpd



