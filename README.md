# Instagram Frontend Deployment on AWS EC2 (Amazon Linux)

## 1)Introduction
   This is a simple Instagram static website project. I made this website using HTML and CSS to look like Instagram. After creating it, I deployed it on Amazon Linux EC2 using Apache server so it can run online with help of pulic ip. This project helped me understand how to host a website on cloud in a basic way.

## 2)Architecture Diagram
![](./img/Screenshot%202026-05-03%20150053.png)

## 3)Deployment Steps
1: Launch EC2 Instance

2:Go to AWS Management Console

3:Launch a new EC2 instance

4:Choose Amazon Linux AMI

5:Select instance type (t3.micro - free tier)

6:select key pair

7:select existing security group

8:click on launce instance

9:connect instance
![](./img/Screenshot%202026-05-01%20150857.png)

10:install the apache and perform commands to deploy website
![](./img/Screenshot%202026-05-01%20150634.png)

11:then copy public ip 
![](./img/Screenshot%202026-05-01%20151116.png)

12:hite that ip on browser to see the website
![](./img/Screenshot%202026-05-01%20150009.png)

## 4)summery
 In this project, I created a simple Instagram-like website using HTML and CSS. Then I launched an Amazon Linux EC2 server and installed Apache to host my website. After that, I uploaded my files to the server and used the public IP to open the website in browser. This helped me understand how a basic website runs on cloud.