> [!NOTE]
> **Lab build.** The scenario and company name come from a guided lab environment. The implementation, the screenshots and the write-up are mine.

Securing Cloud Presence for Midnight Movers: An Azure Network Security Group Implementation

The lab scenario is Midnight Movers, Inc., a moving and storage company in Solingen, Germany, with a "cloud first" IT strategy and a web presence to stand up. This article details the essential step of securing their Ubuntu 18.04 web server in Azure by configuring internet access over TCP port 80 (HTTP) using an Azure network security group (NSG).

![LAB01_Restricting_Access_to_Azure_Virtual_Network_Resources](https://github.com/user-attachments/assets/ffa13816-dff6-4a91-85e0-dc85bcbabde4)

## Connecting to the Ubuntu Virtual Machine

The initial phase involved establishing a secure connection to the pre-provisioned Ubuntu virtual machine. This was achieved by:

1. Locating the virtual machine within the designated Azure resource group in the Azure portal.
2. Copying the **Public IP address** of the virtual machine, which will be referred to as `VM_PUBLIC_IP`.
3. Using an SSH client to connect to the virtual machine using the command: `ssh cloud_user@VM_PUBLIC_IP`.
4. Entering `yes` when prompted and providing the password supplied in the lab instructions.

## Configuring the Web Server

Once connected, the Ubuntu server was configured as a web server through the following steps:

1. Updating the Advanced Package Tool: `sudo apt update`.
2. Installing the Nginx web server: `sudo apt install -y nginx`.
3. Navigating to the web server's root directory: `cd /var/www/html`.
4. Verifying the presence of the default sample web page using `ls` and then deleting it: `sudo rm -f *`.
5. Cloning the Midnight Movers website mockup from the Git repository: `sudo git clone https://github.com/linuxacademy/content-introduction-to-azure-security.git.`.
6. Confirming the files were successfully cloned using `ls -l`.

## Allowing Inbound Internet Traffic

With the web server configured, the next critical step was to enable public access to the website. Initially, navigating to `VM_PUBLIC_IP` in a browser resulted in an error, indicating blocked traffic on port 80. To resolve this, an inbound port rule was configured in the Azure portal:

1. Navigating to the **Networking** section under the virtual machine's settings.
2. Clicking **Add inbound port rule**.
3. Setting the **Destination port ranges** to `80`.
4. Selecting **TCP** as the **Protocol**.
5. Entering `HTTP` as the **Name** for the rule.
6. Clicking **Add** to apply the rule.

<img width="957" alt="HTTP-Inbound" src="https://github.com/user-attachments/assets/94ff8c78-761a-4a26-a636-d9a79a112f71" />

After the rule was successfully added, refreshing the browser pointed to `VM_PUBLIC_IP` displayed the Midnight Movers website, confirming that inbound traffic on TCP port 80 was now allowed.


<img width="960" alt="It_worked" src="https://github.com/user-attachments/assets/2ebdb889-8ed7-4098-b526-769d87343745" />

## Step-by-Step Implementation Highlights

The key steps for implementing this project were:

1. **Connect to Ubuntu VM:** Established an SSH connection to the Azure-based Ubuntu virtual machine.
2. **Install Nginx:** Configured the virtual machine as a web server by installing the Nginx web server software.
3. **Deploy Website Files:** Cloned the website files from a Git repository to the web server's root directory.
4. **Add Inbound NSG Rule:** Configured an Azure Network Security Group rule to allow inbound HTTP traffic (port 80) to the virtual machine from the internet.
5. **Test Connectivity:** Verified that the website was accessible from the internet via the virtual machine's public IP address.

## Key Takeaways

- **Azure Network Security Groups (NSGs) are essential for controlling network traffic to and from Azure resources.** They act as virtual firewalls, allowing or denying traffic based on configured rules.1
- **By default, Azure virtual machines are not accessible from the internet.** Explicit inbound rules must be created in the associated NSG to allow specific traffic, such as HTTP on port 80 for web servers.2
- **NSG rules are processed based on priority.** Understanding and correctly configuring these rules is crucial for ensuring both accessibility and security of cloud resources.1
- **This project demonstrates a fundamental security practice in Azure: explicitly allowing necessary network traffic while blocking all other unsolicited access.** This principle of least privilege is vital for maintaining a secure cloud environment.6

## Concluding thoughts

This project successfully established an online presence for Midnight Movers, Inc. by deploying a web server on an Ubuntu virtual machine in Azure and securing it with an Azure Network Security Group. The configuration of an inbound rule to allow HTTP traffic ensured that prospective customers can access the website, while the NSG provides a foundational layer of security by controlling network access to the virtual machine. This hands-on experience highlights the importance of understanding and utilizing Azure's networking and security features for deploying and protecting cloud-based applications.