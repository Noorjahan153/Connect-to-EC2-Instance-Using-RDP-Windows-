1 What is EC2?
Amazon EC2 (Elastic Compute Cloud) is an AWS service that provides resizable virtual servers in the cloud, which we can use to run applications without managing physical hardware.

2 Which port is required for RDP and why?
Answer:
- Port 3389 is required for RDP because Remote Desktop Protocol uses this port to establish a connection to Windows instances.

3 Can we use SSH to connect to a Windows EC2 instance?
Answer:
- No, SSH is used for Linux instances. Windows EC2 instances use RDP for remote access.

PRACTICAL :

🧱 Step 1: Log in to AWS and Open EC2
 - Log in to the AWS Management Console
 - In the search bar, type EC2
   Open the EC2 Dashboard

🖥️ Step 2: Launch a Windows EC2 Instance
- Click Launch instance
- Name the instance (Example: Windows-EC2-RDP)

Choose AMI
- Select Microsoft Windows Server (2019 or 2022 Base)

Choose Instance Type
- Select t2.micro (1 GB RAM – Free Tier eligible)

Key Pair
- Create a new key pair or select an existing one
- Download the .pem file safely
(Used to decrypt the Windows password)

Network Settings (Security Group)
- Allow:
- RDP (Port 3389) → Source: My IP

This enables Remote Desktop access

Storage
- Keep default storage settings

▶️ Step 3: Launch the Instance

Click Launch instance
- Instance state will change:
- Pending → Initializing
- Running → Ready to use

🔍 Step 4: Check Instance Health
- Go to Status checks
- Ensure 2/2 checks passed

System check
Instance check
✅ This confirms the instance is healthy

🔐 Step 5: Click on Action- click on security- open Get Windows Login Credentials

Select the instance
- Click Connect
- Choose RDP client
- Click Get password
- Upload the .pem key file
- Decrypt password

You will get:
- Username: Administrator
- Password: (auto-generated)

🧑‍💻 Step 6: Connect Using RDP
- Open Remote Desktop Connection on your system
- Enter the Public IPv4 address of the EC2 instance
- Click Connect

Enter:
- Username: Administrator
- Password: (decrypted password)

Click OK

🎉 You are now connected to the Windows EC2 instance.

  















