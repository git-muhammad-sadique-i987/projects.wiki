# Building Scalable Web Applications: An AWS Three-Tier Architecture Project

Welcome to this hands-on project where you'll build a robust, scalable, and highly available web application using Amazon Web Services. Modern applications require architectures that grow with user demand, maintain performance, and ensure availability. The **three-tier architecture** is a foundational pattern, separating applications into layers for **presentation**, **business logic**, and **data management**.

![](https://learn.nextwork.org/projects/static/aws-compute-threetier/architecture-4.0.png)

This project will guide you step-by-step through the process of constructing each of these essential tiers on AWS, demonstrating how they seamlessly integrate to form a fully functional web application. You'll gain practical experience with core AWS services, understanding not just how to deploy components, but also the underlying principles that enable applications to scale from a few users to millions. Get ready to transform theoretical knowledge into tangible, real-world cloud solutions!

Three-tier architecture splits applications into three essential layers:
1. Presentation layer.
2. Logic layer.
3. Data layer.

In the Part-1, you're diving into the **presentation tier,** which is all about how your application interacts with the user — it's the face of your website!

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/three-tier.png)

By focusing on the presentation layer first, you're creating a lightning-fast first impression for your users (thanks to CloudFront).


>**Credits**  
This project structure and learning methodology comes from [NextWork.org](https://learn.nextwork.org) - an exceptional platform for DevOps practitioners who believe in _learning through building_. Their project-based AWS/Kubernetes track provided the foundation for this implementation.
>

<center>
<img src="https://learn.nextwork.org/projects/static/aws-devops-vscode/final-badge.png" width="200" height="200">
</center>

## The Project Roadmap

The project consists of four part as follows: Make sure to follow the rest of this series to build up a fully functional three-tier solution! 🚀

- PART ONE (Presentation Tier): [Website Delivery with CloudFront](https://learn.nextwork.org/projects/aws-networks-cloudfront?track=high)
- PART TWO (Logic Tier): [APIs with Lambda + API Gateway](https://link.nextwork.org/projects/aws-compute-api?utm_source=project-app)
- PART THREE (Data Tier): [Fetch Data with AWS Lambda](https://link.nextwork.org/projects/aws-compute-lambda?utm_source=project-app)
- PART FOUR (putting all three layers together): [Build a Three-Tier Web App](https://link.nextwork.org/projects/aws-compute-threetier?utm_source=project-app)
## Tools & Technologies

- **AWS Services:**
    
    - **Amazon S3 (Simple Storage Service):** For static website hosting and storing web assets.
        
    - **Amazon CloudFront:** Content Delivery Network (CDN) for global content distribution and performance optimization.
        
    - **AWS Lambda:** Serverless compute service for backend logic (API functions, data fetching).
        
    - **Amazon API Gateway:** For creating, publishing, maintaining, monitoring, and securing APIs.
        
    - **Amazon DynamoDB:** Fast and flexible NoSQL database for storing application data.
        
    - **AWS IAM (Identity and Access Management):** For managing permissions and access control (e.g., execution roles, OAC).
        
    - **AWS SDK for JavaScript:** Used within Lambda functions to interact with AWS services.
        
- **Web Technologies:**
    
    - **HTML:** For structuring web content (`index.html`).
        
    - **CSS:** For styling web pages (`style.css`).
        
    - **JavaScript:** For interactive web functionality (`script.js`) and Lambda function logic (Node.js runtime).
        
    - **JSON:** Data interchange format used for API requests/responses, DynamoDB data, and API documentation.
        
    - **Node.js:** JavaScript runtime environment for Lambda functions.
        
    - **REST API:** Architectural style for web services.
        
    - **HTTP Methods:** `GET`, `POST`, `PUT`, `DELETE`, `OPTIONS` for API interactions.
        
- **Browser Tools:**
    
    - **Browser Developer Tools (F12):** For debugging, inspecting web elements, and analyzing network performance (Console, Network tabs).
        

## Key Concepts

- **Three-Tier Architecture:** A software architecture pattern separating an application into Presentation, Logic, and Data tiers for modularity, scalability, and maintainability.
    
    - **Presentation Tier:** The user interface (frontend).
        
    - **Logic Tier:** The application's backend processing (business logic).
        
    - **Data Tier:** Data storage and management.
        
- **Serverless Computing:** Running code without provisioning or managing servers (e.g., AWS Lambda, API Gateway).
    
- **Content Delivery Network (CDN):** A geographically distributed network of proxy servers and their data centers, used to provide high-availability and high-performance access to content (e.g., CloudFront).
    
- **Caching:** Storing copies of data in a temporary location to reduce latency and improve performance.
    
- **Origin Access Control (OAC):** A secure way for CloudFront to access content in S3 buckets without making the buckets publicly accessible.
    
- **Static Website Hosting:** Serving website files (HTML, CSS, JS) directly from a storage service like S3.
    
- **API (Application Programming Interface):** A set of rules defining how software components should interact.
    
- **API Resources:** Specific endpoints within an API that handle different functionalities (e.g., `/users`).
    
- **API Methods:** Actions performed on API resources (e.g., `GET` to retrieve data).
    
- **Lambda Proxy Integration:** A simplified integration type between API Gateway and Lambda, where API Gateway passes the entire request directly to Lambda.
    
- **CORS (Cross-Origin Resource Sharing):** A security mechanism that allows web pages to request resources from a different domain than the one that served the web page.
    
- **DynamoDB Concepts:**
    
    - **Partition Key:** A primary key attribute that determines how data is distributed across partitions in DynamoDB.
        
    - **Schemaless Database:** A NoSQL database where items in a table do not need to have the same set of attributes.
        
- **API Documentation:** Detailed descriptions of an API's functionality, including endpoints, methods, parameters, and responses (e.g., Swagger/OpenAPI).
    
- **Performance Optimization:** Techniques to improve website load times and responsiveness.

## Prerequisites Knowledge

This project is designed to be hands-on and provides step-by-step guidance. While prior expert knowledge is not strictly required, having the following can be beneficial for a smoother learning experience:

- **An AWS Account:** You will need an active AWS account to provision and manage the cloud resources used throughout the project.
    
- **Basic Understanding of Web Concepts:** Familiarity with fundamental web technologies like HTML, CSS, and JavaScript, and how they interact to form a website.
    
- **Basic Understanding of Command-Line Interface (CLI):** While most actions are performed in the AWS console, a general comfort with basic command-line operations can be helpful for debugging or file management.
    
- **Familiarity with a Text Editor:** The project involves editing JavaScript code and JSON files, so basic proficiency with any text or code editor is useful.
    
- **General IT Troubleshooting Skills:** The project includes troubleshooting steps (e.g., diagnosing CORS errors, permission issues), where a logical approach to problem-solving is valuable.

## Table of Contents

- Three-Tier Architecture: Overview
- The Project Roadmap
- Part-1 Website Delivery with CloudFront
    - What You'll Need
    - Key Concepts
    - Roadmap (Part-1)
    - Step-1 Set Up an S3 Bucket
    - Step-2 Upload Website Files
    - Step-3 Set Up a CloudFront Distribution
    - Step-4 Verify your CloudFront Distribution
    - Step-5 Update your CloudFront settings
    - Step-6 Update your S3 bucket's settings
    - Step-7 Compare S3 vs CloudFront (Optional for Experts)
    - Summary (Part-1)
- Part-2 APIs with Lambda + API Gateway
    - What You'll Need
    - Key Concepts
    - Roadmap (Part-2)
    - Three-Tier Architecture - Recap (Logic Tier)
    - Step-1 Create a Lambda Function
    - Step-2 Set Up API Gateway
    - Step-3 Set up an API Resource
    - Step-4 Set up an API Method
    - Step-5 Deploy your API
    - Step-6 Document Your API (Optional for Experts)
    - Summary (Part-2)
- Part-3 Fetch Data with AWS Lambda
    - What You'll Need
    - Key Concepts
    - Roadmap (Part-3)
    - Three-Tier Architecture - Recap (Data Tier)
    - Step-1 Set up DynamoDB
    - Step-2 Add a Table Item
    - Step-3 Create the Lambda Function
    - Step-4 Implement the Lambda Function Logic
    - Step-5 Write a Lambda Function Test
    - Step-6 Grant DynamoDB Access to Lambda
    - Step-7 Re-test Your Lambda Function
    - Step-8 Tighten DynamoDB Security (Optional for Experts)
    - Summary (Part-3)
- Part-4 Build a Three-Tier Web App
    - What You'll Need
    - Key Concepts
    - Roadmap (Part-4)
    - Step-1 Integrate the Tiers
    - Step-2 Validate a Fully Functioning Web App
    - Summary (Part-4)
- Delete your resources
- Troubleshooting Logs

---
# Part-1 Website Delivery with CloudFront

Welcome to the **Deploy a Website with CloudFront**! 🚀

In today's digital world, fast and reliable websites are 👏 crucial 👏

**Slow loading times** can make your users frustrated and can even turn into lost business.

That's why Content Delivery Networks (CDNs), like **Amazon CloudFront,** are a business' secret weapon for delivering content quickly and efficiently around the world.

This project is highly relevant for roles like **Cloud Network Engineer,** **Frontend Engineer,** or **DevOps Engineer**—where it is a key responsibility to optimize website performance and ensure scalable, efficient content delivery.
### What You'll Need:

- An AWS account - [Create one here!](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-creating.html)
### Key Concepts:

- [Amazon S3](https://aws.amazon.com/s3/)
- [Amazon CloudFront](https://aws.amazon.com/cloudfront/)

## Roadmap

In this project get ready to:

- 🪣Create a storage space in S3 for your website's files.
- 🌐 Set up CloudFront to distribute your website globally.
- 🔑 Manage permissions for both S3 and CloudFront.
- 💎 Compare different methods for hosting your website and analyze their performance

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/architecture-complete.png)


## Step-1 Set Up and S3 Bucket

Let's start by creating a storage space for our website's files. Amazon S3 (Simple Storage Service) is our go-to service for storing all sorts of data in the cloud. Think of it as a massive, secure, and reliable hard drive in the sky.

  

**In this step, you're going to:**

- Create a new S3 bucket.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/architecture-1.0.png)

**Log into the AWS Management Console**

- Log in to the AWS Management Console [as your IAM Admin user.](https://signin.aws.amazon.com/oauth?redirect_uri=https%3A%2F%2Fconsole.aws.amazon.com%2Fconsole%2Fhome%3Fstate%3DhashArgs%2523%26isauthcode%3Dtrue&client_id=arn%3Aaws%3Aiam%3A%3A015428540659%3Auser%2Fhomepage&response_type=code&iam_user=true&account=)
    
- Make sure you're in the AWS region closest to you.
    
- Head to the `S3` console.

> **💡 What are S3 buckets?**  
> S3 buckets are like containers in the cloud where you can store your files, just like folders on your computer.
> 
> These buckets hold "objects," which are simply your files. We're creating an S3 bucket so it can hold the files that make up our website.
> 
>   
> **💡 Why are we using S3 in this project?**  
> While the star AWS service in this project is CloudFront, CloudFront is **not** a storage solution. CloudFront is a content delivery network that simply hosts content that is stored somewhere else, like Amazon S3.

  

**Create an S3 Bucket**

- Select **Create bucket**.
    
- Enter a unique **Bucket name,** like `nextwork-three-tier-[your-name]-[random-numbers]`.
    
    - Replace `[your-name]` and `[random-numbers]` with your actual name and a random string of characters.
        
- Leave all other settings as default.
    
- Select **Create bucket.**
    
- Click into your created bucket.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_1.png)

Nice work! Step 1 down, you've just created the bucket that will hold your website files.

## Step-2 Upload Website Files

Now that we have our storage bucket set up, let's fill it with the actual content of our website. Website files include HTML files, CSS stylesheets, JavaScript code, and any other assets like images or videos.

  

**In this step, you're going to:**

- Upload your website files to the S3 bucket.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/architecture-2.0.png)

- Download the following website files (right click on each link, and select **Save link as...**):
    
    - [index.html](https://storage.googleapis.com/nextwork_course_resources/courses/aws/AWS%20Project%20People%20projects/Project%3A%20Website%20Delivery%20with%20CloudFront/index.html)
        
    - [style.css](https://storage.googleapis.com/nextwork_course_resources/courses/aws/AWS%20Project%20People%20projects/Project%3A%20Website%20Delivery%20with%20CloudFront/style.css)
        
    - [script.js](https://storage.googleapis.com/nextwork_course_resources/courses/aws/AWS%20Project%20People%20projects/Project%3A%20Website%20Delivery%20with%20CloudFront/script.js)

> **💡 What is index.html?**  
> index.html is the main file for a website. It's where you organise the text, pictures, and everything that makes up your webpage.
> 
>   
> **💡 What is style.css?**  
> style.css is where you write down the visual appearance of your website's HTML elements. It controls everything from font sizes and colors to layout designs, helping you keep a consistent style across your website.
> 
>   
> **💡 What is script.js?**  
> script.js refers to a JavaScript file that adds interaction to your website. It's where you would write the instructions for making things on your website move or change when you click a button or submit a form.

- Verify what you've downloaded by heading to the **Downloads** folder in your local computer.
    
- Open **index.html** in your browser.
    

> 🙋‍♀️ **How can I open index.html in my browser?**
> 
> 1. Right click on index.html.
>     
> 2. Select **Open With** > select your preferred browser.
>     

- Do you see a simple web page?

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_2.png)


> **💡 Am I setting up a static website?**  
> Yup! A static website consists of a set of HTML, CSS, and JavaScript files that serve website content.

>[!Important]
>Whether a site is a static website or a web app depends on where the code is run:
>- **<span style="color:#ff6e00">Static websites</span>** don't need to communicate with any <span style="color:#ff6e00"> backend cloud resources</span>, like databases, so code or logic is run on the client side i.e. the browser.
>- **<span style="color:#ff6e00">Web apps</span>**, on the other hand, execute code on the <span style="color:#ff6e00">server side</span>. For example, apps that use databases, APIs or Lambda functions in the backend.

**Upload Your Website Files**

- Head back to the S3 console.
    
- Select **Upload**.
    
- Select **Add files.**
    
- Select the three website files in your **Downloads** folder.
    
- Select **Upload.**
    
- Upload success!

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_3.png)


## Step-3 Set Up a CloudFront Distribution

 Now that our website files are uploaded, it's time to introduce **Amazon CloudFront**, our secret weapon for delivering it all over the world.

  

**In this step, you're going to:**

- Set up **CloudFront** to host your site.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/architecture-3.0.png)

**Navigate to CloudFront**

- Head to the `CloudFront` console.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_4.png)

> **💡 What is Amazon CloudFront?**  
> Amazon CloudFront is a Content Delivery Network (CDN), which means it speeds up the distribution of your static and dynamic web content, such as .html, .css, .js, and image files.
> 
>   
> **💡 How does CloudFront speed up distributions?**  
> By using **caching!**
> 
> Caching is the process of storing copies of files in a **cache**, i.e. a temporary storage location, so that they can be accessed more quickly.
> 
> CloudFront caches your website content in multiple servers around the world. When a user requests content that you're serving with CloudFront, the request is routed to the edge location that provides the lowest latency (time delay), so content is delivered with the best possible performance.

**Create a CloudFront Distribution**

- Select **Create a CloudFront distribution**.
    

> **💡 What is a CloudFront distribution?**  
> A CloudFront **distribution** is a set of instructions that tells CloudFront how to deliver your content.
> 
> It specifies where your website's files are stored (called the **origin**), how they should be cached, and other delivery settings like security standards.

- Under **Origin domain,** select your S3 bucket from the dropdown list. Your S3 bucket's name should start with `nextwork-three-tier`

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_5.png)

- For the origin's **Name**, enter `nextwork-three-tier S3 bucket`

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_6.png)


> 💡 **Extra for PROs: What about origin path, what does it mean?**  
> Great question! First of all, a **path** in a URL is a specific location/page on a website. It's the part of the URL that comes after the domain name - for example, in www.nextwork.org/projects/aws-networks-cloudfront, the path is `/projects/aws-networks-cloudfront`, which takes you directly to this CloudFront project instead of another project on our website.
> 
> Paths help organize and structure the content on websites, making it easier for both users and systems like search engines or CDNs like CloudFront find specific information.
> 
> When you set up a CloudFront distribution, you don't have to get CloudFront to distirbute your entire website - you can cherry pick a specific file or section of your website to distribute. To do this, you'd configure your distribution with a specific **origin path.**


- Keep **Origin accesss** as the default setting i.e. **Public**.
    

> **💡 What is Origin Access Control (OAC)?**  
> An **OAC** is a new method of authentication that lets CloudFront prove its identity when requesting content from an S3 bucket.
> 
> This adds an extra layer of security to your website. We'll come back to OAC at Step #6 in this project!
> 
> For now, we're picking the default **Public** setting. This means we're **not** using an OAC and opting to make our entire bucket public instead.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_7.png)

- We'll leave the default settings for **Default cache behavior**.
    

> 💡 **Extra for PROs: What is cache behaviour?**  
> **Cache behavior** settings affects how CloudFront handles caching at edge locations, i.e. the AWS data centers around the world that cache copies of content closer to users. There are over 400 edge locations worldwide!
> 
> Cache behavior settings include options for how long to cache resources, what to do if content isn't cached in an edge location, and more.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_9.png)

- We'll leave the default settings for **Cache key and origin requests**.
    

> 💡 **Extra for PROs: What are cache key and origin requests?**  
> Cache keys and origin requests help CloudFront provide faster access to content, so your users' browsing experience is quicker and more responsive.
> 
> A **cache key** is like a label that helps a system like CloudFront remember a specific version of a webpage or file.
> 
> When you visit a website, the URL you use might have extra bits of information like `"?sort=price"` at the end. These parameters tell the website how you want to view its content, like sorting products by price.
> 
> So, one cached version of a website might show products sorted by price, and another by popularity, each stored under a different cache key.
> 
> **Origin requests** come into play when the cache doesn't have what you're looking for, or it's outdated. These are instructions that tell CloudFront how to update content from the website's original server (the origin). CloudFront can grab the latest content or get versions it hasn't stored yet, so you see up-to-date and relevant information.


![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_10.png)

- We'll leave the default settings for **Function associations - optional**.
    

> 💡 **Extra for PROs: What are function associations?**  
> **Function associations** in CloudFront let you connect AWS Lambda functions with CloudFront events, like automatically updating content before delivery or after it's been viewed by the end user.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_11.png)

- For **Web Application Firewall (WAF),** select **Do not enable security protections.**
    

> 💡 **What is Web Application Firewall (WAF)?**  
> AWS WAF is a **web application firewall**. A WAF protects your website from common threats. For example, a WAF could block traffic from IP addresses that are known for malicious behavior.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_16.png)

- Under the **Settings** section, scroll to the **Default root object** heading.
    

> 💡 **Extra for PROs: We skipped a few settings, what were they about?**  
> In the **Settings** section, we skipped a few options that fine-tune how CloudFront handles your distribution. No stress, the default selections already give you excellent performance and security:
> 
> - **Anycast static IP lists:** This setting lets you deliver traffic from a specific set of IP addresses. It's optional and useful if you need more control over the source of your content delivery.
>     
> - **Price class:** This lets you choose the price class for your CloudFront distribution, which directly impacts how much you'll pay. The more regions you'd like CloudFront to cover, the more expensive (but, don't expect to pay as we're using the Free Tier of CloudFront).
>     
> - **Alternate domain names (CNAMEs):** Here, you can add custom domain names (like `www.example.com`) that you want to use with your CloudFront distribution, instead of the default CloudFront domain name (like d1234.cloudfront.net).
>     
> - **Custom SSL certificate:** An SSL certificate is a digital certificate that process the identity of a website and enables an encrypted connection. Whenever you visit a website securely using HTTPS (instead of HTTP), an SSL certificate is protecting the connection between your browser and the server, so your interactions with the site are private and secure.
>     
> - **Supported HTTP versions:** The HTTP version you're using affects how data is delivered between your users' browsers and the CloudFront server. Each new version aims to improve web performance and security, making your site faster and more enjoyable.  
>     Again, even if you stick with the default settings, CloudFront is designed to provide excellent performance and security, so your content is delivered efficiently and safely to users around the world.
>     

- Enter `index.html` as your **Default root object**.
    

> 💡 **What is the default root object?**  
> The **default root object** is the file that CloudFront should serve when someone visits the root URL of your website.
> 
>  
> **💡 What is the root URL of a website?**  
> The root of a website is the <span style="color:#ff6e00">main URL without any additional paths</span>. For example, `https://www.example.com/` is the root URL.
> 
> When a user visits the root URL, the web server looks for a specific file to serve. In our case, the web server looks for index.html because it is the default root object in our CloudFront distribution.
> 
>   
> **💡 Extra for PROs: How do website links work?**  
> When you click on a website link, your browser sends a request to the web server for a specific file or resource. The server then sends back the requested file, which your browser renders and displays.
> 
> The URL structure determines which file is requested. For example, `https://www.example.com/about.html` would request the file about.html.


![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_14.png)

Ready to review your distribution settings? Before you hit **create**, check that:

- [ ] Your **Origin domain** is set to your S3 bucket
- [ ] Your origin's **Name** is set to nextwork-three-tier S3 bucket
- [ ] Your **Origin accesss** is using the default setting i.e. Public
- [ ] Your **Web Application Firewall (WAF)** is set to **Do not enable security protections**
- [ ] Your **Default root object** is index.html

- Select **Create distribution.**

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_17.png)

Phew! You've just set up a CloudFront distribution from scratch - nice work.


## Setp-4 Verify your CloudFront Distribution

Now that our CloudFront distribution is created, let's see if it's working!

  

**In this step, you're going to:**

- View your CloudFront distributed site.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/architecture-4.0.png)

**Verify Your CloudFront Distribution**

- Copy the distribution domain name. This is the URL that CloudFront will use to serve your website.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_18.png)

- Paste the domain name into your web browser.
    
- Whoops! You'll see a **Site can't be reached** error.

> **💡 Why is there an error?**  
> Don't worry, this is expected! We haven't given CloudFront permission to access our S3 bucket yet.
> 
> By default, S3 buckets are private. CloudFront needs explicit permission to access the files in your bucket.

Great, at least we've visited our CloudFront distribution for the first time 😎

We'll fix this error in the next step, by updating our CloudFront distribution's settings.


## Step-5 Update your CloudFront settings

Let's grant CloudFront the necessary permissions to access our S3 bucket. We'll update our S3 bucket settings too after this!

  

**In this step, you're going to:**

- Update your CloudFront origin's settings.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/architecture-5.0.png)

**Update your CloudFront settings**

- Head back to your **CloudFront** console.
    
- Select **Origins** in your distribution's menu bar.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_20.png)

- In the **Origins** panel, select your origin titled **nextwork-three-tier S3 bucket**.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_21.png)

- Select **Edit**.
    
- Find the **Origin access** setting, which should have **Public** selected.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_22.png)

- Can you tell what the **Origin access** setting means for your bucket?
    

> **💡 What does it mean for Origin access to be public?**  
> If Origin access is public, it means **anyone** can access the content directly from the **origin** i.e. your S3 bucket, not just via CloudFront. This can become a security risk if sensitive data is accessible.

> [!Important]
> **💡 Since origin access is public, why is access still denied in my distribution?**  
> 
> Setting the <span style="color:#ff6e00">origin access to public **doesn't** automatically update</span> the <span style="color:#ff6e00">permissions</span> of the objects in your S3 bucket - for security, the objects are private by default. You'll still need to go to your S3 bucket and set all your objects to **public** for everyone to access them.
>
> So, even if origin access is public, CloudFront can't access your website's content until your objects' access settings are also set to public.

- Change the setting from **Public** to **Origin access control settings (recommended).**
    

>[!Warning]
>**💡 Why are we changing this setting to origin access control?**  
> Normally, if you want to serve files publicly, those files must be **publicly accessible** on S3. This could <span style="color:#ff6e00">potentially expose your S3 content to unwanted access</span> or security threats.

> [!Tip]
> An origin access control (OAC) is a special user for CloudFront that prevents this. An OAC lets you keep your S3 bucket and objects <span style="color:#ff6e00">not publicly accessible</span>, while still making sure they can be accessed through CloudFront.
> 
> **OAC** also gives you granular control over how CloudFront accesses the content. For example, you can add other authentication or security settings to make sure only legitimate users can access your content.

- Under the new **Origin access control** heading, select **Create new OAC**.
    
- Keep the default settings for your OAC.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_23.png)


> **💡 Extra for PROs: What does the signing behavior setting mean?**  
> Signing behavior deals with whether requests to the origin need to be signed (an authentication method). This is great for private content that requires authenticated access.
> 
> Before forwarding a request to the origin i.e. the S3 bucket storing the website files, CloudFront signs the request. This adds a digital signature that the S3 bucket will check for on every incoming request. If the signature is valid, it grants access to the requested object.

We're almost done. You've just created an Origin Access Control (OAC), and now we'll need to update the settings on your S3 bucket's side.

## Step-6 Update your S3 bucket's settings

**In this step, you're going to:**

- Update your S3 bucket's permission settings.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/architecture-6.0.png)

- Still in your CloudFront distribution's settings page, select **Copy policy.**

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_24.png)

- Next, select the shortcut under the popup message. It lets you go straight to your S3 bucket's **Permissions** tab.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_27.png)

- Made it!

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_26.png)

- In your S3 bucket's **Permissions** page, scroll to the **Bucket policy** section.
    
- Select **Edit**.
    
- Paste the policy that you copied into the policy editor.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_28.png)

- Select **Save changes.**
    
- Head back to your CloudFront distribution's settings page.
    
- Select **Save changes.**
    
- Revisit your distribution's URL.
    
- Refresh your tab.
    
- What do you see now?

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_29.png)

- Yay! Congrats on distributing your website over CloudFront.

## Step-7 Compare S3 vs CloudFront (Optional for Experts)

This is an option section tailored for users who want to get more out of this project. Yes i am talking out the Experts!

**get ready to:**

- Enable S3 static website hosting.
    
- Compare S3 vs CloudFront based on the hosted website's URLs, permission settings and performance.
    
- Showcase more advanced skills, like using developer tools to inspect a live site, in your **project documentation.** Stand out from the rest!

**Enable S3 Static Website Hosting**

- In the `S3` console, head back to your bucket.
    
- Select the **Properties** tab.
    
- Scroll down to the **Static website hosting** panel.
    
- Select **Edit.**
    
- Select **Enable** static website hosting.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_31.png)

- For **Index document,** enter `index.html`

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_32.png)

- Select **Save changes.**

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_33.png)

- Open the **Bucket website endpoint** URL.
    

  

Uh oh, a **403 Forbidden** error this time!

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_34.png)

- Keep the tab with the endpoint URL open.
    
- Back in your S3 console, select the **Permissions** tab.
    
- Scroll to the **Block public access (bucket settings)** section and select **Edit**.
    
- Uncheck **Block _all_ public access.** We need our website files to be publicly accessible, so we'll disable this setting.

> **💡 Why uncheck "Block all public access"?**  
> Since we're hosting a static website with S3 this time, we want anyone to be able to access its files. We don't have CloudFront to distribute it for us!
> 
> By unchecking this option, we're allowing public read access to the objects in our bucket.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_35.png)

- Select **Save changes.**
    
- Type `confirm` in the popup box, and select **Confirm**.
    
- Is your website hosted with S3 now?
    
- Refresh the tab with the S3 static website hosting URL open.
    
- Ooops... we're still seeing a **403 Forbidden** error.
    

> [!Caution] 
> **💡 Why do I still get this error?** 
> 
> Unchecking<span style="color:#ff6e00"> **Block all public access** doesn't grant permission</span> to access the objects. It simply **stops blocking** all public access attempts.
> 
> In other words, think of it as another security guard for your bucket's front door, but disabling it doesn't mean you've opened the door yet - it only means than you've sent the guard away, and you **can** open the door to traffic now.

> [!Tip]
> You still need a bucket policy to <span style="color:#ff6e00">explicitly **grant** permissions</span>. When you set up a bucket policy that allows public read access, you're telling AWS to let **anyone** on the internet to read the files in the bucket.
>
>![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/block-all-access.png)

- Back in the **S3** console, scroll to the **Bucket policy** section.
    
- Select **Edit**.
    
- In the bucket policy's editing window, add the following statement:

``` JSON
{
    "Sid": "PublicReadGetObject",
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::nextwork-three-tier-[your-name]-[random-numbers]/*"
}
```

>🙋‍♀️ **How do I add this statement to my JSON policy?**  
Here's a hint!
>
>![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/unprocessed_image_36.png)
>Notice how the screenshot added an extra comma `,` between the two Statements.

- Check: did you replace the placeholder bucket name i.e. `nextwork-three-tier-[your-name]-[random-numbers]`?
    
- Select **Save changes**.
    

  

- Refresh the S3 website endpoint URL.
    
- You should see your website served directly from S3 now!

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_38.png)


**Compare S3 vs. CloudFront Performance Times**

This is truly for the PROs!

Are you ready for another level up?

Let's build our skills in investigating website performance and compare our two hosted sites along the way.

Note: you will need to complete the first part of this section i.e. `Enable S3 Static Website Hosting` before starting this one.

- Head to your **CloudFront** hosted site.
    
- Open your browser's developer tools, usually by pressing **F12** on the keyboard.

> **💡 What are my browser's developer tools?**  
> Browser developer tools are built into most modern web browsers (e.g. Safari, Google Chrome) and gives you options to inspect the HTML, CSS, and JavaScript of a webpage.
> 
> Developer tools are also used to debug errors and see a website's performance e.g. how fast content gets loaded.

- Select **Network** from the menu bar of developer tools.
    

>[!Tip]
**💡 What does the Network tab do?**  
>
> The **Network** tab in the browser's developer tools shows all requests that your browser's made to a server to load the website.
> 
> You get a list of files loaded, data sent and received, and detailed timing of each request.

- Refresh your tab.
    
- Notice the load times of the items in your **CloudFront** delivered website.
    

> **💡 What does load time mean?**  
> Load times mean how quickly content on your website loads.
> 
> The faster the load time, the quicker the user accesses your website content. This is a great way to improve the user experience and can contribute to your site having better search engine rankings!

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_41.png)


- Now revisit your S3 hosted site.
    
- Again, let's open your browser's developer tools (by pressing **F12** on the keyboard).
    
- Select **Network** from the menu bar of developer tools.
    
- Refresh your tab.
    
- Notice the load times of the items in your **S3** hosted website.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/processed_image_40.png)


> **💡 What's the difference?**  
> CloudFront should generally be faster, especially for users located far from your S3 bucket's region.
> 
>   
> **💡 Why would CloudFront be faster?**  
> CloudFront's CDN caches content closer to users globally, while S3 static website hosting serves files directly from a single region.
> 
> This means data travels a much shorter distance from an edge location to the end user.


## Summary

**You've learned how to:**

- 🪣 Create and manage S3 buckets.
    
- ⬆️ Upload files to S3.
    
- 🌐 Set up a CloudFront distribution for lightning-fast content delivery.
    
- 🔑 Secure your S3 bucket using Origin Access Identities.
    
- 💎 Compare S3 static website hosting with CloudFront.

![](https://learn.nextwork.org/projects/static/aws-networks-cloudfront/architecture-complete.png)

Nice one - you've just set up the first tier of a 3-tier architecture!

---
# Part-2 APIs with Lambda + API Gateway

In this project, you'll learn to build an API without having to manage traditional servers. Say hello to AWS Lambda and Amazon API Gateway!

This project is most ideal for roles like **Backend Developer**, **Cloud Architect**, or **Systems Engineer**, where it's important to understand how to set up serverless architecture and manage APIs.

### What You'll Need:

- An AWS account - [Create one here!](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-creating.html)
### Key Concepts:

- [AWS Lambda](https://aws.amazon.com/lambda)
- [Amazon API Gateway](https://aws.amazon.com/api-gateway/)

## Roadmap

In this project, get ready to...

- ⚙️ Develop a serverless Lambda function.
- 🚪 Configure an API with API Gateway.
- 🔌 Connect Lambda with API Gateway.
- 💎 Write JSON documentation for your API.

![](https://learn.nextwork.org/projects/static/aws-compute-api/architecture-complete.png)


## Three-Tier Architecture - Recap

This is the SECOND project of an awesome **three-tier architecture** series.

Three-tier architecture splits applications into three essential layers: presentation, logic, and data.

In this project, you're diving into the **logic tier,** which is all about your app's backend. This is where you write and run the code that translates user actions (e.g. button clicks) to application functionality (e.g. website searches or data processing).

![](https://learn.nextwork.org/projects/static/aws-compute-api/three-tier.png)


We'll talk more about this architecture in later projects - for now, let's focus on Lambda and API Gateway. Make sure to follow the rest of this series to build up a fully functional three-tier solution! 🚀

- PART ONE (Presentation Tier): [Website Delivery with CloudFront](https://link.nextwork.org/projects/aws-networks-cloudfront?utm_source=project-app)
    
- PART THREE (Data Tier): [Fetch Data with AWS Lambda](https://link.nextwork.org/projects/aws-compute-lambda?utm_source=project-app)
    
- PART FOUR (putting all three layers together): [Build a Three-Tier Web App](https://link.nextwork.org/projects/aws-compute-threetier?utm_source=project-app)


## Step-1 Create a Lambda Function

In this step, we'll create a Lambda function.

The function will fetch data from a database and return it to the user. This is a very common use case in web apps.

For example, when a user searches for a product in an online shop, the website's backend needs to query the product database, find the relevant product, and send its details back to the user's browser as swiftly as possible.

  

**In this step, you're going to:**

- Create a new Lambda function.
    
- Configure its settings.
    
- Add some code to retrieve user data.

![](https://learn.nextwork.org/projects/static/aws-compute-api/architecture-1.0.png)

**Navigate to the Lambda service**

- Log in to the AWS Management Console [as your IAM Admin user.](https://signin.aws.amazon.com/oauth?redirect_uri=https%3A%2F%2Fconsole.aws.amazon.com%2Fconsole%2Fhome%3Fstate%3DhashArgs%2523%26isauthcode%3Dtrue&client_id=arn%3Aaws%3Aiam%3A%3A015428540659%3Auser%2Fhomepage&response_type=code&iam_user=true&account=)
    
- Make sure you're in the AWS region closest to you.
    
- Head to the `Lambda` console.

> **💡 What is AWS Lambda?**  
> **AWS Lambda** is a service that lets you run code without needing to manage any computers/servers - Lambda will manage them for you.
> 
> Lambda runs your code only when you need it to (so you're not paying for any idle time).
> 
> It also scales automatically, from a few requests per day to thousands per second - all you need to do is supply your code in one of the languages that Lambda supports.


![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_1.png)

**Create a new Lambda function**

> **💡 What is a Lambda function?**  
> A Lambda **function** is a piece of code that you run in AWS Lambda.
> 
> You write Lambda functions to do things like process data, respond to events, or run automated tasks.

- Select **Create a function**.
    
- Select **Author from scratch**.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_2.png)

**Configure the Lambda function**

- For **Function name**, enter `RetrieveUserData`.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_4.png)

- For **Runtime**, select a runtime using **Node.js**.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_5.png)


> **💡 What does runtime mean?**  
> The **runtime** is like the environment where your code lives and runs.
> 
> While you write code in a programming language, the runtime provides the actual environment where that code runs. For example, Python code needs a Python runtime environment.

> [!Important]
> Selecting the <span style="color:#ff6e00">right runtime</span> for your AWS Lambda function makes sure it has everything (i.e. <span style="color:#ff6e00">dependencies</span>) needed to run efficiently.
   
> **💡 What is Node.js?**  
> **Node.js** is a popular **JavaScript** runtime environment.
> 
> Traditionally, JavaScript is used for scripts that run right in your web browser, handling tasks like animations and form validations. This browser-based setup means all the JavaScript action happens on your device after the web page loads.
> 
> But with Node.js, you can take JavaScript to the server side. Now, you're running scripts on a server before anything even reaches the browser.
> 
> This is a big deal because it lets developers use JavaScript for both frontend and backend tasks, which makes development much more efficient. You can use Node.js to build things like server-side apps, command-line tools, or even chat with databases using JavaScript.
> 
> In our case, we're using Node.js to create the backend for a web app.

- For **Architecture**, select **x86_64**. This selects the type of processor the function will run on. Most use cases are fine with x86_64.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_6.png)

> **💡 What does architecture mean?**  
> **Architecture** refers to the type of hardware (specifically, the processor) that your AWS Lambda function uses. By selecting an architecture, you're making sure that your code runs efficiently and is optimized for the specific processor it will run on.
> 
> **x86_64** is a widely-used architecture in many computers and servers.
> 
>   
> **💡 Woah, did you just say hardware? I thought Lambda is serverless**  
> Even though AWS Lambda is serverless, which means you don't have to manage any servers or worry about the infrastructure, it still runs on physical servers behind the scenes.
> 
> Even though you're not directly handling the hardware, you still need to select an architecture that AWS manages for you.

- Select **Create function**.
    
- Success!

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_3.png)

> **💡 What's in my Lambda function's page?**  
> The Lambda function's page in the console shows you everything about your function—its code, configuration settings like memory and timeout, and metrics on how it's performing.
> 
> We'll use it to add our function's code next.

**Add the code**

- Scroll down to the **Code source** panel.
    
- Copy and paste the following code into the code editor, replacing `YOUR_REGION` with your actual AWS region (e.g., `us-west-2`):

``` Javascript

// Import individual components from the DynamoDB client package
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, GetCommand } from "@aws-sdk/lib-dynamodb";

const ddbClient = new DynamoDBClient({ region: 'YOUR_REGION' });
const ddb = DynamoDBDocumentClient.from(ddbClient);

async function handler(event) {
    const userId = event.queryStringParameters.userId;
    const params = {
        TableName: 'UserData',
        Key: { userId }
    };

    try {
        const command = new GetCommand(params);
        const { Item } = await ddb.send(command);
        if (Item) {
            return {
                statusCode: 200,
                body: JSON.stringify(Item),
                headers: {'Content-Type': 'application/json'}
            };
        } else {
            return {
                statusCode: 404,
                body: JSON.stringify({ message: "No user data found" }),
                headers: {'Content-Type': 'application/json'}
            };
        }
    } catch (err) {
        console.error("Unable to retrieve data:", err);
        return {
            statusCode: 500,
            body: JSON.stringify({ message: "Failed to retrieve user data" }),
            headers: {'Content-Type': 'application/json'}
        };
    }
}

export { handler };
```

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_7.png)


> [!Important]
> **💡 What does this code do?**  
> This code sets up a <span style="color:#ff6e00">Lambda function</span> that <span style="color:#ff6e00">retrieves data</span> from a <span style="color:#ff6e00">DynamoDB</span> table.
> 
> It looks for specific user data based on a 'userId' and returns that data. If there's an error e.g. the userId doesn't exist in the database, it returns an error message.

> [!Caution] 
> We haven't set up the DynamoDB table or userID yet - those will come in the next project!

- Check: Make sure you've updated the placeholder region `YOUR_REGION` to your own region code.

**Deploy the function**

- Select **Deploy**. This saves your code and makes the function ready to use.
    
- Check for the Deployment successful in the bottom right corner of the console.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_8.png)

Great work! You've just set up a Lambda function.

## Step-2 Set Up API Gateway

Now that we have our Lambda function ready, we need a way to access it. This is where API Gateway comes in.

> **💡 What is an API?**  
> An **API**, or Application Programming Interface, is a way for different software systems to talk to each other. It's like a <span style="color:#ff6e00">messenger</span> that carries requests and responses between systems.
> 
> In this project, we're creating an API that carries requests from your user's browser to your Lambda function.

**In this step, you're going to:**

- Create a new API in API Gateway.
    
- Configure the API's settings.

![](https://learn.nextwork.org/projects/static/aws-compute-api/architecture-2.0.png)

**Navigate to API Gateway**

- In the AWS Management Console, head to the API Gateway console.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_9.png)

> **💡 What is Amazon API Gateway?**  
> Amazon API Gateway is an AWS service that makes it easy for developers to create, publish, maintain, monitor, and secure APIs at any scale.
> 
> It manages incoming traffic, directing them to the correct services, and makes sure only authorized requests get through.
> 
>   
> **💡 What is the relationship between APIs and Lambda?**  
> **API Gateway** acts as the "front door" to our Lambda function. It receives requests and then forwards them to Lambda functions for processing.
> 
> **Lambda** processes the request, then sends the response through the API Gateway back to the user.

> [!Tip]  
> **💡 Why do we need the API Gateway?**  
> 
> Directly exposing Lambda functions to user requests isn't best practice, because Lambda doesn't have built in security or API management features.
> 
> API Gateway brings in <span style="color:#ff6e00">authentication</span> and <span style="color:#ff6e00">authorization</span> features, and advanced API management capabilities (e.g. request routing) that make your app more efficient.

**Create a new API**

- Scroll down the list of available API types.
    

> **💡 What are the different API types?**  
> API Gateway supports different types of APIs, like REST, HTTP, and WebSocket. Each type is suited for different use cases, whether it’s maintaining a standard web API (REST), providing real-time capabilities (WebSocket), or routing requests (HTTP).

- Find **REST API**.
    

> 💡 **What is a REST API?**  
> A **REST API** (Representational State Transfer) is type of API that uses HTTP methods to interact with resources (more on HTTP methods later in this step).
> 
> REST is popular because it's simple and can be used with virtually any programming language. We're using a REST API today to set up an API that connects the user with your Lambda function.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_10.png)

- Select **Build**.
    

  

**Configure the API**

- Under API details, select **New API.**

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_11.png)

- For **API name**, enter `UserRequestAPI`.
    
- For **API endpoint Type**, select **Regional**.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_12.png)

> **💡 What are endpoint types?**  
> **Endpoint types** define the scope of your API's availability. **Regional** endpoints are accessible within a specific AWS region, which is great for localized applications because it has low latency for clients in that region.
> 
>   
> **💡 What are the other endpoint types?**  
> Besides Regional, there are Edge-Optimized (for global applications) and Private (for internal networks) endpoints.
> 
> Each serves different needs depending on how and where you want your API accessed.

- Select **Create API**.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_13.png)


Nice work setting up that API! The API will be the front door to our Lambda function, letting users access the function via HTTP requests.

> **💡 What's in my API's page?**  
> Your API’s page in the AWS Console provides a dashboard view of your API, including its methods, deployments, and settings. It's the central hub for managing and monitoring your API.

So good, that's the API Gateway set up.

To start using the API, we need to figure out how we can make requests to the API Gateway.


## Step-3 Set up an API Resource

In this step, we'll create an API resource.

Resources are like the different sections or pages of your API. They help organize how your API handles different requests.

**In this step, you're going to:**

- Create a new resource in your API.

![](https://learn.nextwork.org/projects/static/aws-compute-api/architecture-3.0.png)

**Create a resource**

- Under **Resources**, select **Create resource**.
    

> **💡 What are API resources?**  
> **API resources** are individual endpoints within your API that handle different parts of its functionality.
> 
> For example, an API for a messaging app might have separate resources for retrieving messages and for retrieving user profiles.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_14.png)

- For **Resource name**, enter `users`.
    

> **💡 What are resource path and resource name?**  
> A **resource path** is the URL path used to access that resource, e.g. `/messages` for retrieving messages and `/users` for retrieving user profiles.
> 
> The **resource name** is used in the API Gateway to refer to that resource, helping you manage and reference it easily in the console.

- Select **Create resource**.
- Select the **/users** resource.

Well-done!! We're getting really close now. Great work creating the API resource.

Since a resource can be used for many different kinds of actions, we'll need to define what each of those actions are.

## Sep-4 Set up an API Method

To round off our API's setup, let's create an API method. Methods are things you can do with a resource.

For example, you can use a GET method to retrieve data, a POST method to create data, a PUT method to update data, and a DELETE method to delete data. The list goes on!

**In this step, you're going to:**

- Create a GET method for the **users** resource.
    
- Connect the GET method to your Lambda function.

![](https://learn.nextwork.org/projects/static/aws-compute-api/architecture-4.0.png)

**Create a method**

- In the **Methods** panel, select **Create method**.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_17.png)

- Select **GET** from the **Method type** dropdown.
    

> **💡 What are methods?**  
> **API methods** define the actions you can perform on a resource.
> 
> They are based on standard HTTP methods, which are different commands that let you interact with data over the internet. For example:
> 
> 1. `GET` to retrieve,
>     
> 2. `POST` to add,
>     
> 3. `PUT` to update, and
>     
> 4. `DELETE` to remove data.


**Configure the method**

- Select **Lambda Function** for the **Integration type**.
    

>[!Important]
**💡 What are integration types?**  
> 
> **Integration types** are the <span style="color:#ff6e00">backend services</span> that can fulfill an API request. This setting determines how API Gateway passes the request data to the backend and processes the response.
> 
> By selecting a **Lambda function** as the integration type, API Gateway can directly call your AWS Lambda function each time someone uses an API endpoint:
> 
> 1. When API Gateway gets a request, it sends it directly to your Lambda function.
>     
> 2. Your Lambda function takes care of the request, processes it, and sends the result back to API Gateway.
>     
> 3. API Gateway passes that response on to the user.

- Switch on **Lambda proxy integration**.
    

> **💡 Extra for PROs: What is a Lambda proxy integration?**  
> **Lambda proxy integration** is a setting that simplifies the connection between API Gateway and Lambda.
> 
> Normally, when the user interacts with the website, a request (e.g. a request for data from a database) goes straight to the API Gateway. This request contains multiple parts, like headers, query parameters, path parameters and more.
> 
> The API Gateway has the massive task of breaking down the request and reformat it in a way that the Lambda function can process. Once Lambda returns a response (e.g. retrieved data from the database), API Gateway needs to map the response back into a format expected by the client.
> 
> With Lambda proxy integration, API Gateway doesn't need to reformat the user's request. Instead, it passes the entire request—headers, query parameters, path parameters, and body directly to Lambda. The Lambda function itself will have to be capable of processing the request internally.

    
![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_20.png)

- For the **Lambda function**, make sure the default region selected is where you've created your function.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_21.png)

- Select your `RetrieveUserData` function.
    

> **Why do I select a Lambda function?**  
> The Lambda function you select will be the function that gets triggered when that API method is called.
> 
> In this case, when the GET method for the `/users` resource is called, API Gateway will pass that request to the Lambda function you set up. When the function runs, Lambda will retrieve user data in a DynamoDB table.

- Select **Create method**.
    
- Method created!

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_22.png)


Method done = API setup DONE! 😮‍💨

That's great, we'll just need to deploy our API and see it in action.

## Step-5 Deploy your API

Finally, let's deploy our API. Deploying makes our API accessible through a public endpoint, so we can actually start using it.

It's like publishing a website - once it's deployed, anyone can access it!

  

**In this step, you're going to:**

- Deploy your API to a new stage.

**Deploy the API**

- Select **Deploy API**.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_23.png)

- For **Stage**, select **New stage**.
    

> **💡 What does stage mean in Lambda?**  
> In API Gateway, a **stage** is a snapshot of your API at a specific point in time.
> 
> API Gateway lets you deploy different versions of your API to different stages. This way, you can easily control who accesses what version of your API and when.
> 
> Usually, developers work on new features or changes in a **development** stage of the API, test new features in the **testing** stage, then deploy in in the **production** stage.

- For **Stage name**, enter `prod`.
    

> **💡 Why is the stage called prod?**  
> `Prod` stands for production.
> 
> Production is the live environment where your API is fully working, and there is live traffic and real users using the API too.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_24.png)

- Select **Deploy**.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_25.png)

- Deployment success!

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_27.png)


> **💡 What is on the 'prod' stage's page?**  
> This page shows you settings, metrics, and logs for your API when it’s in production.

  

**Visit your API**

- On the same page, find your prod stage's **Invoke URL.**
    

> **💡 What is the invoke URL?**  
> The invoke URL is the URL where your API can be used.
> 
> In real world scenarios, developers use the `prod` stage's invoke URL into their live application's code, so users are using the live/production version of the API.

- Copy the **Invoke URL**.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_28.png)

- Access the URL in a new tab on your browser.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_29.png)

Dang it - you'll get an error because we haven't set up our DynamoDB table yet. That's okay!

The API set up is all done, which means you've still learnt how to create a serverless API (how cool is that). We'll get to creating the DynamoDB table and connecting that with this API in the next project.

## Step-6 Document Your API (Optional for Experts)

This is an option section tailored for users who want to get more out of this project. Yes i am talking out the Experts!

**get ready to:**

- Write documentation (in JSON!) for your API.
    
- Publish and download your documentation.
    
- Showcase more advanced skills with APIs in your **project documentation.** Stand out from the rest!

**Navigate to the Documentation Section**

- Return to the **API Gateway** console.
    
- From the left hand sidebar, find the section dedicated to **API: UserRequestAPI**.
    
- Select the **Documentation** tab.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_33.png)

> **💡 What is API documentation?**  
> API documentation is a detailed description of an API's functionality, including its endpoints (e.g. `/users`), methods (e.g. `GET`), parameters (e.g. `userId`), and responses (e.g. errors or success response).
> 
> Good documentation is crucial for developers to understand how to use the API correctly and efficiently.

**Create Documentation**

- Select **Create documentation part.**

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_34.png)

- For **Documentation type,** select **API**.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_36.png)

> **💡 What are the different documentation types?**  
> In API Gateway, you can select documentation types to decide the scope of your documentation, from high-level overviews to detailed descriptions of specific request and response structures.
> 
> You can write documentation of the API as a whole, or individual resources, methods, and models.

- In the code window, enter the following JSON documentation:

``` JSON
{
  "description": "The UserRequestAPI manages user data retrieval and manipulation. It supports operations to retrieve user details based on unique identifiers.",
  "baseURL": "https://yo8z6vf1ql.execute-api.us-east-2.amazonaws.com/"
}
```

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_31.png)

> **💡 What does this documentation say?**  
> This documentation gives a high-level overview of your API.
> 
> We're simply writing a description of the API and its base URL. Easy peasy!

>[!Caution]
>- Check: Have you replaced the placeholder `baseURL` with your API's URL?


![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_42.png)

> **🙋‍♀️ How do I find my API's URL?**
> 
> 1. In the API Gateway console's left hand navigation panel, select **API settings.**
>     
> 2. Under the API details section, copy the **Default endpoint.**
>![](https://learn.nextwork.org/projects/static/aws-compute-api/unprocessed_image_37.png)

- Select **Create docmentation part.**
    

  

**Publish Your Documentation**

> **💡 What does publishing my documentation do?**  
> Publishing your documentation lets you export your work in a special file type (either Swagger or OpenAPI). Then, you can use external tools like [Swagger UI](https://swagger.io/tools/swagger-ui/) or [ReDoc](https://redocly.com/redoc) can then use your OpenAPI documentation to generate beautiful, interactive web pages about your API.
> 
> This lets other developers explore your API directly through their browsers.

- Select **Publish documentation**.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_39.png)

- Select the **prod** stage.
    

> **💡 Why do I select a stage when I publish documentation?**  
> Selecting a stage when publishing documentation makes sure that your documentation is consistent with the API version deployed to that stage.
> 
> This means you can write different versions of documentation across different stages of your API lifecycle, such as development, testing, and production.

- Enter `1` as your **Version**.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_40.png)

- Select **Publish**.
- Select **Download documentation**.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_32.png)

- Keep the default specification type.
    

> **💡 What are the two API specification types?**
> 
> 1. **Swagger** (aka Swagger 2.0) is a popular format for describing REST APIs. Swagger lets developers define an entire API, including available endpoints, operations on each endpoint, operation parameters, authentication methods, and contact information, in a format that both people and machines can understand.
>     
> 2. **OpenAPI** is actually the latest version of Swagger (surprise)! Swagger was donated to the OpenAPI Initiative, so the latest specification (i.e. standard for writing documentation) has been renamed from Swagger 3.0 to OpenAPI 3.
>     

- In the **Export API** popup, select **Export with API Gateway extensions.**

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_43.png)

> **💡 Why are we exporting with extensions?**  
> Exporting with extensions lets you see additional API settings specific to API Gateway, like the documentation you've added in the API Gateway console.

- Select **Export API.**
    
- Open the downloaded documentation.
    
- Scroll to the **x-amazon-apigateway-documentation** section near the bottom of the document.

![](https://learn.nextwork.org/projects/static/aws-compute-api/processed_image_41.png)

> **💡 What else is in this documentation? Why are they here?**  
> The other text in this file are documentation that API Gateway has automatically generated for you!
> 
> You can see metadata like your API's version and title, resources (`/users`), and methods (like `GET`) you can perform on these endpoints.
> 
> The main difference between the automatically generated documentation and the manually written part in your API is the level of customization and specificity in each section. In your written documentation, you can address specific questions, add insights, or guide the user through the API’s functionality in a more user-friendly way.

Nice work, you've just learnt how to write and publish your own API documentation!

## Summary

You've just built your first serverless API with Lambda and API Gateway!

**You learned how to:**

- 🐑 Create and configure a Lambda function.
    
- 🚪 Set up and configure an API in API Gateway.
    
- 🧱 Create resources and methods within your API.
    
- 🚀 Deploy your API to a live stage.

Nice one - you've just set up the second tier of a 3-tier architecture!


---
# Part-3 Fetch Data with AWS Lambda

Welcome to this project on **Fetching Data with AWS Lambda!** 🌟

Imagine building applications that can grow effortlessly to handle thousands or millions of users **without managing a single server.** That's the power of serverless computing!

This project is your introduction to serverless and you will learn how to use a serverless AWS Lambda function to retrieve data from a DynamoDB table.

This is perfect for roles such as **Backend Developers**, **Cloud Engineers**, and **Cloud Architects**-where it is a key responsibility to create **scalable** cloud solutions that handle large amounts of data efficiently.

### What You'll Need:

- An AWS account - [Create one here!](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-creating.html)
### Key Concepts:

- [AWS Lambda](https://aws.amazon.com/lambda)
- [Amazon API Gateway](https://aws.amazon.com/api-gateway/)
- [Amazon DynamoDB](https://aws.amazon.com/dynamodb/)

### Roadmap

In this project, get ready to...

🗄️ Create a database table to store user data.
🐑 Create a serverless function to retrieve user data.
📝 Write tests to validate if your function can fetch data from DynamoDB.
🔑 Secure your serverless function with proper permissions.
💎 Secure your database with an inline policy

### Three-Tier Architecture - Recap

This is the THIRD project of an awesome **three-tier architecture** series. You can do this project standalone, or as a part of this series.

Three-tier architecture splits applications into three essential layers: presentation, logic, and data.

In this project, you're diving into the **data tier,** which is all about how you store and manage the data relevant to your application.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/three-tier.png)

We'll talk more about this architecture in later projects - for now, let's focus on Lambda and DynamoDB. Make sure to follow the rest of this series to build up a fully functional three-tier solution! 🚀

- PART ONE (Presentation Tier): [Website Delivery with CloudFront](https://link.nextwork.org/projects/aws-networks-cloudfront?utm_source=project-app)
    
- PART TWO (Logic Tier): [APIs with Lambda + API Gateway](https://link.nextwork.org/projects/aws-compute-api?utm_source=project-app)
    
- PART FOUR (putting all three layers together): [Build a Three-Tier Web App](https://link.nextwork.org/projects/aws-compute-threetier?utm_source=project-app)

### Step-1 Set up DynamoDB

In this step, we'll create a DynamoDB table to store some user data.

  

**In this step, you're going to:**

- Create a DynamoDB table.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/architecture-1.0.png)

**Head to the DynamoDB console**

- Log in to the AWS Management Console [as your IAM Admin user.](https://signin.aws.amazon.com/oauth?redirect_uri=https%3A%2F%2Fconsole.aws.amazon.com%2Fconsole%2Fhome%3Fstate%3DhashArgs%2523%26isauthcode%3Dtrue&client_id=arn%3Aaws%3Aiam%3A%3A015428540659%3Auser%2Fhomepage&response_type=code&iam_user=true&account=)
    
- Make sure you're in the AWS region closest to you.
    
- Head to the `DynamoDB` console.
    

> **💡 What is DynamoDB?**  
> DynamoDB is one of AWS's database services. It stands out as a fast and flexible way to store data, which makes it a great choice for apps that need quick access to large volumes of data e.g. games.
> 
> If you enjoy using DynamoDB in this project, make sure to check out the [Load Data into DynamoDB](https://link.nextwork.org/projects/aws-databases-dynamodb?utm_source=project-app) project!

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_36.png)

**Create the DynamoDB table**

- Select **Create table**.
    
- For **Table name**, enter `UserData`.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_37.png)

- For **Partition key**, enter `userId`.
    

> **💡 What is a partition key?**  
> A partition key is the heart of how DynamoDB organizes data. Think of it as a label that you can use to group similar items. Under the hood, the partition key is how DynamoDB spreads out your data across different servers for quick access and efficient querying.
> 
> Every item in your table _must_ have a unique partition key.


![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_38.png)

- Select **String** as the data type for the partition key.
    
- Leave the default settings for the rest of the options.
    
- Select **Create table**.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_1.png)

Great stuff! You've taken the first big step in this project and set up your DynamoDB table.

### Step-2 Add a Table Item

Now that we have our DynamoDB table set up, let's add some sample data so we can see our Lambda function in action later.

  

**In this step, you're going to:**

- Add a sample user to your `UserData` table.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/architecture-2.0.png)

**Add a table item**

- Once the table status changes to **Active**, select your `UserData` table.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_1.png)

- Select **Explore table items**.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_2.png)

- At the **Items returned** panel, select **Create item**.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_3.png)

- Select **Switch to JSON view**.
    

> **💡 Why is there a JSON view in DynamoDB?**  
> Under the hood, DynamoDB stores your data in JSON! By switching to JSON view, you can edit your data in a code format instead of filling out a form.
> 
> This is also a great way to save time - if you have data with lots of attributes, you wouldn't want to fill each of them out one by one for every item.

- Toggle off **View DynamoDB JSON**.
    

> **💡 What is DynamoDB JSON?**  
> DynamoDB JSON is a special flavor of JSON used by DynamoDB that's a bit more specific. It tells your database exactly what type of data each piece is (e.g. a string or a number) on top of storing the data's values.
> 
> We won't be writing in DynamoDB JSON so we can stick with the simpler JSON format, so we can turn this off.

- Paste the following JSON into the editor:

``` JSON
{
  "userId": "1",
  "name": "Test User",
  "email": "test@example.com"
}
```

> **💡 What does this JSON code say?**  
> This JSON code defines a new item for our `UserData` table.
> 
> This item represents a user with...
> 
> - A `userId` of **`1`**
>     
> - A `name` of **`Test User`**, and
>     
> - An `email` of **`test@example.com`**
>     
> 
>   
> Notice how we didn't have to add **name** or **email** as new attributes (i.e. table fields) beforehand!
> 
> DynamoDB is **schemaless**, meaning you can add attributes as you need, and every item in your database can have a different set of attributes. This flexibility is one of the key benefits of using a NoSQL database like DynamoDB.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_39.png)

- Select **Create item**.
    
- Verify that the item was created successfully. You should see it listed in the **Items returned** tab.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_40.png)

Phew! That's a piece of data in our DyanmoDB table now. Awesome to have some sample data we can use for the rest of this project.


### Step-3 Create the Lambda Function

>[!Caution]
>**Proceed to next step if you've already created Lambda function in previous part of this project.**

Time for Lambda to enter the picture!

Now that our DynamoDB table and data are set up, let's set up a function that can retrieve table items on demand.

  

**In this step, you're going to:**

- Set up a Lambda function.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/architecture-3.0.png)

**Create the function**

- Navigate to the `Lambda` service in the AWS Management Console.
    

> **💡 What is AWS Lambda?**  
> **AWS Lambda** is a service that lets you run code without needing to manage any computers/servers - Lambda will manage them for you.
> 
> Lambda runs your code only when you need it to (so you're not paying for any idle time).
> 
> It also scales automatically, from a few requests per day to thousands per second - all you need to do is supply your code in one of the languages that Lambda supports.

- Select **Create function**.
    

> **💡 What is a Lambda function?**  
> A Lambda **function** is a piece of code that you run in AWS Lambda.
> 
> You write Lambda functions to do things like process data, respond to events, or run automated tasks.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_5.png)

- Select **Author from scratch**.
    

> **💡 There are other ways to create a Lambda function?**  
> Yup! We'll create ours from scratch (i.e. we're writing the function code ourselves), but Lambda functions can be created from blueprints, cloned from existing functions in your account, imported from a ZIP file, or deployed through a repository to jumpstart development.

- For **Function name**, enter `RetrieveUserData`.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_6.png)

- For **Runtime**, choose a **Node.js** runtime.
- Expand the **Change default execution role** arrow.
- Keep **Create a new role with basic Lambda permissions**.
    

> **💡 What's an execution role?**  
> An execution role is an IAM role for your Lambda function. It defines what the function is allowed to do, e.g. accessing other AWS services like DynamoDB.
> 
> By default, AWS creates a role for Lambda with basic permissions for writing logs to CloudWatch. That's why you could see an error message when you tested your Lambda function!
> 
>   
> **💡 Why do we need an execution role?**  
> Security! We don't want our Lambda function to have unlimited access to everything in our AWS account.
> 
> The execution role makes sure the function only has the permissions it needs to do its job, minimizing the potential for security vulnerabilities.
> The message at the bottom that says "Lambda will create an execution role named RetrieveUserData-role-9w66kle5".


![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_8.png)

- Select **Create function**.
    

Easy as! Is your Lambda setup all done?

Well, although we've created a function, it's not going to do anything until we write its code. Let's do that next.

## Step-4 Implement the Lambda Function Logic

>[!Caution]
>**Skip this step if you've already added code and deployed that Lambda function previously**

Let's get coding! We'll write the code that retrieves user data from our DynamoDB table.
 
**In this step, you're going to:**

- Add code to your Lambda function to retrieve data from DynamoDB.
    
- Deploy the function.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/architecture-4.0.png)

**Add the code**

- In the Lambda code editor, replace the existing code with the following:

``` JAVA

// Import individual components from the DynamoDB client package
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, GetCommand } from "@aws-sdk/lib-dynamodb";

const ddbClient = new DynamoDBClient({ region: 'YOUR_REGION' });
const ddb = DynamoDBDocumentClient.from(ddbClient);

async function handler(event) {
    const userId = event.queryStringParameters.userId;
    const params = {
        TableName: 'UserData',
        Key: { userId }
    };

    try {
        const command = new GetCommand(params);
        const { Item } = await ddb.send(command);
        if (Item) {
            return {
                statusCode: 200,
                body: JSON.stringify(Item),
                headers: {'Content-Type': 'application/json'}
            };
        } else {
            return {
                statusCode: 404,
                body: JSON.stringify({ message: "No user data found" }),
                headers: {'Content-Type': 'application/json'}
            };
        }
    } catch (err) {
        console.error("Unable to retrieve data:", err);
        return {
            statusCode: 500,
            body: JSON.stringify({ message: "Failed to retrieve user data" }),
            headers: {'Content-Type': 'application/json'}
        };
    }
}

export { handler };
```


> **💡 What's this code doing?**  
> The first half of the code uses the **AWS SDK** for JavaScript to interact with DynamoDB.
> 
> It takes a `userId` as input, grabs the corresponding data from the `UserData` table, and returns it to you.
> 
> The second half of the code (i.e. beginning with `try {)` handles potential errors during the database operation, so you get a tailored error message that tells you what went wrong.
> 
>   
> **💡 What is AWS SDK?**  
> The **AWS Software Development Kit (SDK)** is a set of tools that let developers build apps that interact with AWS.
> 
> Think of it like a library of pre-written code that lets you use AWS services without having to write all the code yourself. It gives you functions and classes that simplify common tasks, like creating an S3 bucket or launching an EC2 instance.
> 
> There's a different SDK for different programming languages or platforms, and JavaScript is one of them! Your code uses the AWS SDK to use pre-written functions for communicating with DynamoDB and getting data from a table. Without the SDK, you'd have to manually write the code to interact with AWS, which would be much more complex and error-prone.

- Make sure you've replaced `YOUR-REGION` with your actual AWS region code (e.g., `us-east-1`).

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_9.png)

- Select **Deploy**.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_44.png)

- We'll wait until the deployment is successful...
- Check: Is your deployment a success?

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_15.png)

Great! You've just written and deployed the Lambda function's code. It should be working now, let's give it a test.

## Step-5 Write a Lambda Function Test

Let's test our Lambda function to make sure it's working. Lucky for us, AWS Lambda comes with a handy testing feature we can use.

  

**In this step, you're going to:**

- Create a test event for your Lambda function.
    
- Run the test and observe the results.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/architecture-5.0.png)

**Create and run the test**

- Still in your Lambda function, select the **Test** tab.
    

> **💡 What does the Test tab do?**  
> The Test tab is your playground for running your Lambda function.
> 
> In a function test, you can send fake events to your function to see how it would react.
> 
> In our case, we're writing tests that lets us see how our function would react if we made a data request.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_10.png)

- In the **Event JSON** panel, enter the following JSON:

``` JSON
    {
      "queryStringParameters": {
        "userId": "1"
      }
    }
```

>**💡 What will this test do?** 
> 
In this test, we're asking our Lambda function to search for an item in our DynamDB table. The item needs to have a userID of `1`  <br>
**💡 Why are we entering the test in JSON?**  
>
By using JSON to input test data, we ensure it's in a format that’s easy for Lambda to understand and work with.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_11.png)

- Select **Test**.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_12.png)

- Yay! Looks like we've got a successful test?

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_13.png)

- Expand the **Details** arrow for your successful test.
    
- Nevermind, we have an error!

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_17.png)


> **🙋‍♀️ I don't see the same error**  
> Did you get an `ENOTFOUND` error instead?
>
>![](https://learn.nextwork.org/projects/static/aws-compute-lambda/UNFRAMED.png)
> 
> Check whether you've correctly replaced YOUR-REGION with your actual AWS region (e.g., us-east-1) in the function code.

- Expand the full error message.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_42.png)

- Can you tell why we've run into an error?
    

> **💡 Why did you get this error?**  
> Even though we created an execution role for our Lambda function, we haven't given it explicit permission to access our DynamoDB table. This means DynamoDB is currently blocking off our Lambda function from reading the table's items!
> 
> Because Lambda can't read any items, it has no choice but to tell us that its access was denied.
> 
>   
> **💡 Why did the test still show as a success, when your access was actually denied?**  
> The "success" message simply means the function itself could run (there are no errors with the code), it doesn't mean the function achieved what you want it to do!

## Step-6 Grant DynamoDB Access to Lambda
Let's fix that permissions issue! We'll give our Lambda function the necessary permissions to read data from our DynamoDB table.

  

**In this step, you're going to:**

- Grant your Lambda function read access to DynamoDB.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/architecture-6.0.png)

**Grant DynamoDB access to Lambda**

- Switch to the **Configuration** tab in your Lambda function.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_18.png)

- Select **Permissions**.
    

> **💡 What is in the Permissions tab?**  
> The Permissions tab shows the execution role linked with your Lambda function and the permissions given to that role. It's where you control what your function is allowed to access.

- Select the execution role name (it will look something like `RetrieveUserData-role-xxxxxxxx`).

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_19.png)

- This shortcut will take you to the IAM console, with your Lambda function readily open.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_20.png)

- Select **Add permissions**.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_21.png)

- Select **Attach policies**.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_22.png)

  - Type `DynamoDB` in the search bar.

Ooo, we have four different permission policies that grants access to DynamoDB.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_24.png)

- To figure out which permission policy to apply, first it's best to head back to the error message.
    
- What was the specific action that was denied?
    
- Aha, it was **GetItem**!

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_43.png)

> **💡 Why are we reviewing the error message again?**  
> 
> Reviewing the error message tells us exactly which permissions the Lambda function lacks.
> 
> To solve the access denied error, we can add a permission policy that give us the permissions we're lacking!

- Head back to the policy set up page.
    
- Expand the bottom two permission policies - can you spot the **GetItem** permission?

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_25.png)


> [!Caution]
> **What do "AWSLambdaDynamoDBExecutionRole" and "AWSLambdaInvocation-DynamoDB" do?**
> 
> - <span style="color:#ff6e00">**AWSLambdaDynamoDBExecutionRole**</span> gives your Lambda function the <span style="color:#ff6e00">permissions to see a DynamoDB **stream**</span> i.e. a live news feed of changes to your tables (like new, updated, or deleted items) in the last 24 hours.
> 
> - <span style="color:#ff6e00">**AWSLambdaInvocation-DynamoDB**</span> is used to automatically <span style="color:#ff6e00">trigger</span> your Lambda functions in <span style="color:#ff6e00">response to events</span> captured in DynamoDB stream. You'd use this in apps where you need immediate action based on data changes—for example, if a user should get a notification when they add a new product to their in-app shopping cart.

- Now expand **AmazonDynamoDBReadOnlyAccess**.
    
- Can you spot **GetItem** in the policy?

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_27.png)

- Yess, we can!
    
- Select **AmazonDynamoDBReadOnlyAccess** as the permission policy we'll use.

>[!Caution]
**💡 What about "AmazonDynamoDBFullAccess"?**  
> 
> AmazonDynamoDBFullAccess lets you do <span style="color:#ff6e00">everything</span> with DynamoDB, like creating, deleting, and managing tables. It also lets you read and write data.
>
> If your Lambda function only needs to read data, you don't need this level of access. Granting this permission when you don't need it can make your resources **<span style="color:#ff6e00">less secure</span>**. For example, if someone gets unauthorized access to your function, they could manipulate or delete crucial data by editing your function, which could disrupt your service or lead to data loss.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_23.png)

- Select **Add permissions**.
    

Yay! Permissions added. This means your Lambda function should be able to read DynamoDB table items.

## Step-7 Re-test Your Lambda Function

Let's re-run our test and make sure our Lambda function now has the necessary permissions to access DynamoDB.

  

**In this step, you're going to:**

- Re-run the Lambda function test.
    
- Validate that your Lambda function now works!

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/architecture-7.0.png)

**Re-run the test**

- Head back to the **Test** tab in your Lambda function.
    
- Select **Test**.
    

  

You should now see a successful test execution _without_ the `AccessDeniedException` error.

Yay! The response should show the user data we added in our DynamoDB table.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_41.png)

> [!Important]
> **💡 What are some uses cases of what I've built today?**  
> 
> Lambda can be a <span style="color:#ff6e00">**serverless backend** </span>for web apps, grabbing data from DynamoDB when a user logs in or interacts with your app. For example...
> 
> 1. Lambda can help customers find products, get product information or see their order history by fetching data from DynamoDB.
>     
> 2. Lambda can help social media apps fetch user profiles or automatically retrieve all content (e.g. videos or images) linked with a profile.
>     
> 3. Lambda can help news sites or blogs fetch articles based on user queries.


## Step-8 Tighten DynamoDB Security (Optional for Experts)

This is an option section tailored for users who want to get more out of this project. Yes i am talking out the Experts!

**get ready to:**

- Update your Lambda function's permission policies.
    
- Validate that your Lambda function still works.

- Switch to the **Configuration** tab in your Lambda function.
    
- Select **Permissions**.
    
- Select the execution role name (it will look something like `RetrieveUserData-role-xxxxxxxx`). This will take you to the IAM console.
    
- Select **AmazonDynamoDBReadOnlyAccess**.
    
- Select **Remove**.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_45.png)

- Select **Remove** again at the popup.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_46.png)

- Select **Add permissions** and then **Create inline policy**.

> [!Warning]
> **💡 Why use an inline policy instead of a managed policy like AmazonDynamoDBReadOnlyAccess?**
>   
> While `AmazonDynamoDBReadOnlyAccess` grants <span style="color:#ff6e00">read-only access to _all_ your DynamoDB tables</span>, an inline policy allows for more granular control. In this case, we only want our Lambda function to access the `UserData` table, so an inline policy is more secure.
> 
> It's just like the reason why we gave our Lambda function `ReadOnlyAccess` instead of full access earlier in this project. We're now narrowing permissions even more - let's take out the unnecessary permissions that `ReadOnlyAccess` is still giving us.


![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_28.png)

You can complete this part in either the **Visual** editor or in **JSON**

> **💡 What's the difference between using the visual editor vs JSON?**  
> The final policy you create is exactly the same, but the process looks different.
> 
> With the visual editor, you're using a more beginner friendly, guided interface that breaks up policy writing into checkboxes and dropdowns.
> 
> With JSON, you're writing the policy directly without guidance. It's more challenging, but is a more efficient solution if you're familiar with policy writing.

**OPTION A:** **Visual Editor**

- Stay on this tab.
    
- Under **Select a service**, enter `DynamoDB`

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_29.png)

- Under the **Resources** tab, select **Specific**.
    
- Select **Add ARNs**.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_31.png)

Fill out the details for your DyanmoDB table's ARN.

- Under **Resource region**, enter the region code where you deployed the table.
    
- Under **Resource table name**, enter `UserData`
    
- Select **Add ARNs.**

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_30.png)

- Skip the steps in OPTION B and move on straight to **Create Your Policy.**

**OPTION B: JSON**

- Choose the **JSON** tab.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_47.png)

- Replace the existing JSON with the following:

``` JSON
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "DynamoDBReadAccess",
            "Effect": "Allow",
            "Action": [
                "dynamodb:GetItem"
            ],
            "Resource": [
                "arn:aws:dynamodb:YOUR-REGION:YOUR-ACCOUNT-ID:table/UserData"
            ]
        }
    ]
}
```

- Remember to replace `YOUR-REGION` with your AWS region and `YOUR-ACCOUNT-ID` with your AWS account ID.
    
- You can find your account ID at the upper right corner of the AWS Management Console (select your IAM user's name).

**Create Your Policy**

- Select **Next**.
    
- For the **Policy name**, enter DynamoDB_UserData_ReadAccess

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_33.png)

- Select **Create policy**.
    
- You should be able to see it in the **Permissions Policies** tab now.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_34.png)

- Go back to your Lambda function's **Test** tab.
    
- Select **Test** again.
    
- You should be able to see the results for your DyanamoDB table's items again.
    

Nice work! You've tightened the Lambda function's permission settings and still validated that the function works.

## Summary

High five! You've built a Lambda function that retrieves data from a database – no servers required (how cool).

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/architecture-complete.png)

You've just learned how to:

- 🗄️ Set up a DynamoDB database.
    
- 🐑 Create and configure an AWS Lambda function.
    
- 💻 Write code to interact with DynamoDB using the AWS SDK.
    
- 🧪 Test your Lambda function.
    
- 💎 Tighten permission settings for your Lambda function.

---
# Part-4 Build a Three-Tier Web App

**Three-tier** architecture is a way to organize web applications. It divides an app into three tiers to make your application easier to manage and scale.

Think of it like a layer cake: the top layer (the presentation tier) is what the user sees and interacts with, the middle layer (the logic tier) is the brains of your app that processes data, and the bottom layer (the data tier) stores data in a database.

This is not required, but we recommend learning about each tier separately before starting this project:

1. **Presentation** Tier: [Website Delivery with CloudFront](https://learn.nextwork.org/projects/aws-networks-cloudfront)
    
2. **Logic** Tier: [APIs with Lambda + API Gateway](https://learn.nextwork.org/projects/aws-compute-api)
    
3. **Data** Tier: [Fetch Data with AWS Lambda](https://learn.nextwork.org/projects/aws-compute-lambda)


### What You'll Need:

- An AWS account - [Create one here!](https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-creating.html)
### Key Concepts:

- [AWS Lambda](https://aws.amazon.com/lambda)
- [Amazon API Gateway](https://aws.amazon.com/api-gateway/)
- [Amazon DynamoDB](https://aws.amazon.com/dynamodb/)
- [Amazon S3](https://aws.amazon.com/s3/)
- [Amazon CloudFront](https://aws.amazon.com/cloudfront/)

## Roadmap

In this project get ready to:

 - 🔗 Connect all these services together seamlessly for your **three-tier architecture.**
## Step-1 Integrate the Tiers

We've built all three tiers of our application!

Now, it's time to connect them. We'll update our index.html file to make a request to our API Gateway endpoint and display the returned data.

  

**In this step, you're going to:**

- Update your script.js file with JavaScript code to make an API request.
    
- Verify that the data is displayed on your website.

![](https://learn.nextwork.org/projects/static/aws-compute-threetier/architecture-4.0.png)

**Verify API Functionality**

Let's test our API:

- Head back into your `API Gateway` console.
    
- Copy your prod stage API's **Invoke URL**.

![](https://learn.nextwork.org/projects/static/aws-compute-threetier/processed_image_9.png)

- Append `/users?userId=1` to the end of the URL you've copied.  
    
- Run the edited URL in your web browser.
    
- You can see your table's data getting returned by the API.

![](https://learn.nextwork.org/projects/static/aws-compute-threetier/processed_image_6.png)

That's the logic and data tier's integration verified ✅

**Verify the distributed website**

Now let's check our distributed website on CloudFront.

- Find your distributed site's URL in the CloudFront console again.
    
- Open the URL in your browser.
    
- Try entering `1` in the userId field and selecting **Get User Data**.
    
- Do you see data returned to you?

OOo not yet...

![](https://learn.nextwork.org/projects/static/aws-compute-threetier/processed_image_19.png)


Let's investigate what's happened.

  

**Update the connection between the presentation and logic tiers**

Where do you think your website is connected to your Lambda function?

- You can troubleshoot frontend errors using your browser's developer tools.
    
- Open your browser's developer tools, usually by pressing **F12** on the keyboard.
    

> **💡 What are my browser's developer tools?**  
> Browser developer tools are built into most modern web browsers (e.g. Safari, Google Chrome) and gives you options to inspect the HTML, CSS, and JavaScript of a webpage.
> 
> Developer tools are also used to debug errors and see a website's performance e.g. how fast content gets loaded.

- Select the **Console** tab.

![](https://learn.nextwork.org/projects/static/aws-compute-threetier/processed_image_8.png)

- Refresh your page.
    
- Aha! There's an error... it's referencing a URL `https://[YOUR-PROD-API-URL]/users?userId=1`

![](https://learn.nextwork.org/projects/static/aws-compute-threetier/processed_image_17.png)

>**💡 Where is this URL?**  
Read the entire error message - notice that it actually references where you can find this URL:
>
![](https://learn.nextwork.org/projects/static/aws-compute-threetier/unprocessed_image_18.png)
>
That's right, this URL is in line 9 of our script.js file.

- Open your local computer's **Downloads** folder.
    
- Open **script.js** in a code/text editor.
    
- Aha, there's a line that directly references `[YOUR-PROD-API-URL]`

![](https://learn.nextwork.org/projects/static/aws-compute-threetier/processed_image_12.png)


- Looks like we've found our missing piece. <span style="color:#ff6e00"> We still need to update a placeholder that's inside script.js. </span>
    
- Head back into your **API Gateway** console.
    
- Select **Stages** from the left hand sidebar. If you can't find it, make sure you've selected **`UserRequestAPI`** from the console homepage.
    
- Copy your prod stage API's **Invoke URL**.
    
- Paste this in **script.js**, making sure you're replacing `[YOUR-PROD-API-URL]` in the script.
    
- Save your changes.

**Upload the Updated script.js**

- Head back to the S3 console.
    
- Select **Upload**.
    
- Select **Add files.**
    
- Select the updated script.js in your **Downloads** folder.
    
- Select **Upload.**
    
- Upload success!

![](https://learn.nextwork.org/projects/static/aws-compute-threetier/processed_image_7.png)


## Step-2 Vaidate a Fully Functioning Web App

It's time to validate our web app one more time - can we search for items in the application now?

  

**In this step, you're going to:**

- Test your CloudFront site again.
    
- Resolve an error on the browser side (yup, one last error coming through)!

**Verify Your CloudFront Site**

- Access your website through the CloudFront URL again.
    
- Can you see your data now?
    

Dang it, it's still a no!

- Use the **Console** developer tool to investigate your error this time.

![](https://learn.nextwork.org/projects/static/aws-compute-threetier/processed_image_1.png)


> [!Important]
> **💡 What is the error this time?** <br>
>![](https://learn.nextwork.org/projects/static/aws-compute-threetier/unprocessed_image_2.png)
>
>
> The **CORS (Cross-Origin Resource Sharing)** error you're encountering happens because your API Gateway is not configured to allow requests from your CloudFront URL.
> 
> API Gateway is only allowing requests directly from its **Invoke URL**!
> 
> To resolve this, you'll need to <span style="color:#ff6e00">enable CORS</span> on your <span style="color:#ff6e00">API Gateway</span> so that it can accept requests from the domain where your frontend is hosted.

   
> **💡 What is CORS?**  
> **CORS (Cross-Origin Resource Sharing)** is like a security bouncer for your browser. It decides whether your frontend (like your CloudFront-hosted site) is allowed to talk to a backend server (like API Gateway).
> 
> By default, browsers are super cautious—they <span style="color:#ff6e00">don’t let one website access resources</span> from **<span style="color:#ff6e00">another domain</span>** (e.g. your frontend trying to call your API Gateway) unless the backend explicitly says it's okay.
> 
> In this case, because CORS isn’t configured in API Gateway, the browser freaks out and blocks the request from CloudFront, giving you those annoying CORS errors.
> 
> So, we need to enable CORS on your API Gateway. This is like handing the browser a VIP list that says, "Yep, the CloudFront URL is trusted—let it through."

**Configure CORS on API Gateway**

- Head back to the **Amazon API Gateway** console in your AWS account.
    
- Navigate to the **Resources** tab.
    
- Select the **/users** resource.
    
- Select **Enable CORS**.

![](https://learn.nextwork.org/projects/static/aws-compute-threetier/processed_image_10.png)

- In the CORS configuration, check both **GET** and **OPTIONS** under **Access-Control-Allow-Methods**.

>**💡 What is OPTIONS?**  
OPTIONS is another method that browsers use to do a pre-check of your CORS settings.

![](https://learn.nextwork.org/projects/static/aws-compute-threetier/processed_image_11.png)

- Enter your **CloudFront distribution domain name** as the **Access-Control-Allow-Origin** value. This will allow requests from your CloudFront domain to your API.

![](https://learn.nextwork.org/projects/static/aws-compute-threetier/processed_image_3.png)

- Select **Save**.

**Deploy Your API**

>[!Important]
>After enabling CORS, you must <span style="color:#ff6e00">redeploy</span> your API for the changes to take effect:

- Select **Deploy API.**
    
- Choose your deployment stage i.e. **prod**.
    
- Click **Deploy** to update the stage.
    

  

**Add CORS Headers in Your Lambda Function**

> [!Important]
> **💡 What are we doing in our Lambda function?**  
> You're using Lambda Proxy Integration for your GET method (this was st up in earlier part)!
> 
> When proxy integration is enabled, API Gateway simply forwards the request to your Lambda function and expects the Lambda to return the full <span style="color:#ff6e00">HTTP response</span>, including the CORS headers.
> This means the <span style="color:#ff6e00">CORS headers</span> must be added directly in your <span style="color:#ff6e00">Lambda function response</span>, not within API Gateway.

- Update your Lambda function code to include the **Access-Control-Allow-Origin** header in the response:

``` JAVASCRIPT

// Import individual components from the DynamoDB client package
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, GetCommand } from "@aws-sdk/lib-dynamodb";

const ddbClient = new DynamoDBClient({ region: 'YOUR_REGION' });
const ddb = DynamoDBDocumentClient.from(ddbClient);

async function handler(event) {
    const userId = event.queryStringParameters.userId;
    const params = {
        TableName: 'UserData',
        Key: { userId }
    };

    try {
        const command = new GetCommand(params);
        const { Item } = await ddb.send(command);

        if (Item) {
            return {
                statusCode: 200,
                headers: {
                    'Content-Type': 'application/json',
                    'Access-Control-Allow-Origin': '*' // Allow CORS for all origins, replace '*' with specific domain in production
                },
                body: JSON.stringify(Item)
            };
        } else {
            return {
                statusCode: 404,
                headers: {
                    'Content-Type': 'application/json',
                    'Access-Control-Allow-Origin': '*'
                },
                body: JSON.stringify({ message: "No user data found" })
            };
        }
    } catch (err) {
        console.error("Unable to retrieve data:", err);
        return {
            statusCode: 500,
            headers: {
                'Content-Type': 'application/json',
                'Access-Control-Allow-Origin': '*'
            },
            body: JSON.stringify({ message: "Failed to retrieve user data" })
        };
    }
}

export { handler };
```

- Check: Have you updated `YOUR_REGION` to your region's code?
    
- For security best practice, replace `*` with your CloudFront domain name. Keeping `Access-Control-Allow-Origin` means you're allowing everyone to use your API, but we should restrict access to just your CloudFront distribution.

![](https://learn.nextwork.org/projects/static/aws-compute-threetier/processed_image_4.png)

- Select **Deploy** to deploy your updated function.

**The Final Test...**

- Let's do one more refresh of our CloudFront domain name.
    
- WOAHH, you should now see the data fetched from DynamoDB displayed on your website!

![](https://learn.nextwork.org/projects/static/aws-compute-threetier/processed_image_5.png)

What a win!

## Summary

You just built a three-tier web application on AWS. That's a huge accomplishment!

Give yourself a pat on the back (or a high five to your computer screen).
## Delete your resources

Now that you've successfully built and tested your three-tier web application, it's time to clean up your AWS resources.

This will help us avoid incurring unnecessary costs.

**Resources to delete:**

- [ ] 🌎 The **CloudFront** distribution (do this first!)
- [ ] 🪣 The **S3** bucket.
- [ ] ⚙️ The **Lambda** function.
- [ ] 🚪 The **API**.
- [ ] 💾 The **DynamoDB** table.

> 💡 Make sure to delete the distribution **before** you delete the S3 bucket.
> 
> If you delete the S3 bucket first, your CloudFront distribution will point to a non-existent origin. This could cause some errors with deleting the distribution itself!

### Delete the CloudFront Distribution

- In the `CloudFront` console, select your distribution.
    
- Select **Disable.**
    
- Wait for the distribution status to change to **Disabled.**
    
- Select **Delete.**
    

> 🙋‍♀️ **The Delete button isn't working.**  
> If the **Delete** option isn't available, it means CloudFront is still propagating your distribution to edge locations.
> 
> Wait a few minutes, until a new timestamp appears under the **Last modified column**, then try deleting again.

### Delete the S3 Bucket

- In the `S3` console, select your bucket.
    
- Select **Empty.** Confirm the deletion.
    
- Select **Delete.** Confirm the deletion again.
    

  

### Delete the API

- Navigate to the API Gateway service in the AWS Management Console.
    
- Select your API (`UserRequestAPI`).
    
- Select **Actions** and select **Delete API**.
    
- Confirm the deletion.
    

  

### Delete the Lambda function

- Navigate to the Lambda service in the AWS Management Console.
    
- Select your function (`RetrieveUserData`).
    
- Select **Actions** and select **Delete**.
    
- Confirm the deletion.
    

  

### Delete the DynamoDB table

- Head to the `DynamoDB` service.
    
- From the left hand navigation bar, select **Tables**.
    
- Select the `UserData` table.
    
- Select **Delete**.

![](https://learn.nextwork.org/projects/static/aws-compute-lambda/processed_image_48.png)

> **💡 What are these warnings about?**
> 
> - **Delete all CloudWatch alarms:** Keep this **checked ✅** Deleting any CloudWatch alarms associated with this table will save you from unnecessary charges.
>     
> - **Create an on-demand backup:** Keep this **unchecked** ❌ You can create a backup of your table to save for the long term, so you restore your data to its exact state before deleting it. Additional charges apply for on-demand backup and restore, so we won't use this option.
>     

- Type `confirm` to confirm the deletion.
    
- Select **Delete**.

Absolutely — here’s your updated troubleshooting log with **Phase 3 removed**, and the final working setup reflecting direct fetch from **API Gateway** via `script.js`.

---

# 🛠 Troubleshooting Logs

### 🧪 Phase 1: Lambda Test Event Fails

- ❌ Error:
    
    ```
    Cannot read properties of undefined (reading 'userId')
    ```
    
- 🔍 Cause:  
    Lambda expected `event.queryStringParameters.userId`, but test event had incorrect structure.
    
- ✅ Fix:  
    Updated test event to:
    
    ```json
    {
      "queryStringParameters": {
        "userId": "1"
      }
    }
    ```
    

---

### 🌐 Phase 2: API Gateway Returns 403 (Missing Authentication Token)

- ❌ Error:
    
    ```
    "Missing Authentication Token"
    ```
    
- 🔍 Cause:  
    Called endpoint without configuring or deploying the `/users` resource and method.
    
- ✅ Fixes:
    
    - Created `GET /users` method using Lambda Proxy integration
    - Deployed to `prod` stage

---

### 🧼 Phase 3: CloudFront Served Cached `script.js`

- ❌ Symptom:
    
    - DevTools showed stale `script.js` still referencing `[YOUR-PROD-API-URL]`
- 🔍 Cause:
    
    - CloudFront cached an outdated version of `script.js`
- ✅ Fix:
    
    - Created CloudFront **invalidation** for `/script.js`
    - Forced browser to load fresh version (e.g. with `?v=2` query or hard refresh)

---

### 🧰 Phase 4: CORS Errors on API Response

- ❌ Error:
    
    - Browser blocked request with:
        
        ```
        Access to fetch at ... from origin ... has been blocked by CORS policy
        ```
        
- 🔍 Cause:
    
    - Lambda function did not include required CORS headers in response
- ✅ Fixes:
    
    - Enabled CORS in API Gateway for `/users` method
    - Updated Lambda handler to return:
        
        ```js
        headers: {
          'Content-Type': 'application/json',
          'Access-Control-Allow-Origin': '*'
        }
        ```
        

## 🧠 Lessons Learned

- Always structure Lambda test events to match API Gateway proxy format.
- Deploy API Gateway methods after configuration changes.
- Invalidate CloudFront assets when updating S3 files.
- CORS configuration must be applied in both API Gateway and Lambda.
- Directly using API Gateway URL in `fetch()` avoids proxy-related issues.
