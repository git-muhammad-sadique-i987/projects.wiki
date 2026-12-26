# Infrastructure and Network Engineering Write-Ups

*Muhammad Sadique · Lead Infrastructure Engineer*

I'm an infrastructure and network engineer. Since 2014 I have worked in government data centres, across the network, the virtualization platform and the facility that keeps both running. That work has included bringing 456 edge firewalls and switches from three vendors onto one security baseline, centralising administrator sign-in on TACACS+, clustering the firewall that carried more than a hundred site VPNs, and operating a large vSphere, vSAN and NSX estate.

Alongside it I take on client work, mostly migrations, production deployments and secure access design, and I keep building labs to stay current in cloud.

This wiki is where I write that work up. Each piece tries to explain the problem, the design choices and what I would do differently next time, not only the commands.

## Where to start

If you have five minutes, read the [edge hardening case study](https://github.com/git-muhammad-sadique-i987/projects/wiki/Hardening-456-Edge-Devices-A-Layered-Security-Programme). It shows how I approach a large estate. If your interest is migration or recovery work, the [Nutanix to Hyper-V report](https://github.com/git-muhammad-sadique-i987/projects/wiki/Nutanix-AHV-to-Hyper-V-Oracle-Linux-Migration) is the most detailed account of a hard problem solved against a deadline.

## Production case studies

A three-part series on network security work in a large government network. Site names, addressing, dates and production configuration are left out, and the configuration examples are written for the articles.

| Part | Case study | What it covers |
|---|---|---|
| 1 | [Hardening 456 Edge Devices](https://github.com/git-muhammad-sadique-i987/projects/wiki/Hardening-456-Edge-Devices-A-Layered-Security-Programme) | One layered security baseline across Juniper, Huawei and Cisco-style devices, rolled out site by site and checked from the centre |
| 2 | [One Login Path for Three Vendors](https://github.com/git-muhammad-sadique-i987/projects/wiki/One-Login-Path-for-Three-Vendors-Centralised-AAA-with-TACACS) | Central authentication, role-based access and command accounting with TACACS+ |
| 3 | [When One Firewall Carries Every Site](https://github.com/git-muhammad-sadique-i987/projects/wiki/When-One-Firewall-Carries-Every-Site-Firewall-HA-VPN-and-DR-BCP) | Clustering the aggregation firewall, running it as the hub for more than a hundred site VPNs, and proving the DR plan in a live exercise |

A separate case study, on the facility side of the same kind of work.

| Case study | What it covers |
|---|---|
| [HVAC Cooling Fault that took The Entire Data Centre Down](https://github.com/git-muhammad-sadique-i987/projects/wiki/HVAC-Cooling-Fault-that-took-The-Entire-Data-Centre-Down) | Cooling units that faulted together, traced by elimination to an AVR (Automatic Voltage Regulator) set about 10 volts too low. Generator running hours fell 73 percent in the year after the fix |

## Client engagements

| Write-up | Client | What it covers |
|---|---|---|
| [Nutanix AHV to Hyper-V Migration](https://github.com/git-muhammad-sadique-i987/projects/wiki/Nutanix-AHV-to-Hyper-V-Oracle-Linux-Migration) | A private-sector client | Moving Oracle Linux ERP workloads across hypervisors by hand with open-source tooling after a commercial converter failed, and diagnosing three different boot failures on the way |
| [Shipping a Laravel CMS to Production](https://github.com/git-muhammad-sadique-i987/projects/wiki/Shipping-a-Laravel-Complaint-Management-System-to-Production) | A government client in the maritime sector | A tag-based release workflow, an atomic cutover with layered rollback, and runbooks for the development team on a restricted VPS |
| [Secure Remote Lab Access](https://github.com/git-muhammad-sadique-i987/projects/wiki/UET-Peshawar-Secure-Remote-Lab-Access) | UET Peshawar | Two open-source designs for students to reach campus workstations from home, both built and tested, with a recommendation and the questions that decide it |

## Data

| Write-up | What it covers |
|---|---|
| [Power BI Dashboard for General Election 2024](https://github.com/git-muhammad-sadique-i987/projects/wiki/Power-BI-Dashboard-for-General-Election-2024-%28KPK-Province%29) | A 14-page operational dashboard over 13,500 geolocated polling stations, built on a 20-table model with incident tracking and maps |

## Labs and guided builds

> [!NOTE]
> These are lab builds. The scenarios and company names come from guided lab environments and course projects. The implementation, the screenshots and the write-ups are mine.

**Azure**

- [Point-to-site VPN](https://github.com/git-muhammad-sadique-i987/projects/wiki/A-Step%E2%80%90by%E2%80%90Step-Guide-to-Point%E2%80%90to%E2%80%90Site-VPN)
- [Network security groups](https://github.com/git-muhammad-sadique-i987/projects/wiki/Azure-Network-Security-Group-Implementation)
- [Application Gateway and layer 7 routing](https://github.com/git-muhammad-sadique-i987/projects/wiki/Azure-Application-Gateway-Layer-7-Routing-for-a-Seasonal-Traffic-Spike)
- [Hub and spoke with VNet peering for remote IT support](https://github.com/git-muhammad-sadique-i987/projects/wiki/Securing-Remote-IT-Support-in-Azure:-A-Practical-Hub-and-Spoke-Implementation)
- [Private DNS](https://github.com/git-muhammad-sadique-i987/projects/wiki/Streamlining-Azure-Connectivity:-Implementing-Private-DNS-for-Big-Ben-Corporation)

**AWS**

- [A three-tier web application](https://github.com/git-muhammad-sadique-i987/projects/wiki/Building-Scalable-Web-Applications:-An-AWS-Three%E2%80%90Tier-Architecture-Project) with S3, CloudFront, Lambda, API Gateway and DynamoDB
- [A CI/CD pipeline](https://github.com/git-muhammad-sadique-i987/projects/wiki/DevOps-%E2%80%90-Complete-CICD-Pipeline-With-AWS-CodePipeline) with CodePipeline, CodeBuild and CodeDeploy
- [A Kubernetes backend on EKS](https://github.com/git-muhammad-sadique-i987/projects/wiki/Automating-Backend-Deployment:-EKS-with-Kubernetes) with images in ECR

## Code

- [An EC2 web server and its network, in Terraform](https://github.com/git-muhammad-sadique-i987/projects/tree/main/AWS/IaC%20Project%20-%20Deploy%20of%20Webserver%20on%20EC2%20with%20Terraform). A VPC, subnets, routing, security groups and the instance, with a README that reviews what I would change for production.

## Get in touch

The best way to reach me is [LinkedIn](https://www.linkedin.com/in/muhammad-sadique-i987/).
