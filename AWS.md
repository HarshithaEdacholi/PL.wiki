Amazon Web Services (AWS) relies on five foundational services—EC2, S3, Lambda, VPC, and IAM—to handle computing, storage, networking, and security in the cloud. Understanding how these five core building blocks work together gives you the foundation needed to architect almost any application on AWS.
Here is a complete breakdown of what each service does, how it works, and how they connect.

1. IAM (Identity and Access Management)

The Security Guard
IAM controls who can access your AWS account and what actions they are allowed to perform. By default, every new user or service starts with zero permissions.
• Core Components:
	• Users: Individual people (like developers) who log into AWS.
	• Groups: Collections of users (e.g., "Admins" or "Developers") to assign permissions in bulk.
	• Roles: Temporary credentials assumed by AWS services (e.g., giving an EC2 server permission to read files from S3 without hardcoding passwords).
	• Policies: JSON documents that explicitly define permissions (Allow or Deny specific actions on specific resources).
• Golden Rule: Follow the Principle of Least Privilege—only grant the exact permissions required to do a job, nothing more.

2. VPC (Virtual Private Cloud)

The Private Network
A VPC is your own isolated, virtual data center inside AWS. It dictates how your resources communicate with each other and with the outside internet.
• Core Components:
	• Subnets: Smaller network segments inside your VPC. Public subnets have a route to the internet (for web servers); Private subnets are isolated from the internet (for databases).
	• Internet Gateway (IGW): The bridge that connects your VPC to the public internet.
	• Route Tables: Rules that determine where network traffic is directed.
	• Security Groups: Virtual firewalls attached to individual resources (like EC2) that control incoming and outgoing traffic by port and IP address.

3. EC2 (Elastic Compute Cloud)

The Virtual Servers
EC2 provides resizable computing capacity—essentially virtual machines (VMs) running Linux or Windows that you rent by the second or hour.
• Key Concepts:
	• AMI (Amazon Machine Image): The template containing the operating system and pre-installed software used to launch a server.
	• Instance Types: Hardware configurations tailored to workloads (e.g., t3.micro for general testing, c6i for heavy compute, r6i for memory-intensive tasks).
	• EBS (Elastic Block Store): Virtual hard drives attached to your EC2 instances so data persists even if the server restarts.
• Best For: Traditional applications, long-running background processes, or workloads where you need full control over the operating system.

4. Lambda

Serverless Compute
Lambda lets you run code without provisioning, patching, or managing servers. You simply upload your code (in Python, Node.js, Java, Go, etc.), and AWS automatically runs it in response to events.
• How It Works:
	• Event-Driven: Code executes only when triggered (e.g., an API request, a scheduled timer, or a new file uploaded to S3).
	• Auto-Scaling: Scales from zero to thousands of parallel executions automatically.
	• Billing: You pay strictly for the compute time consumed in milliseconds; when your code isn't running, you pay nothing.
• Best For: APIs, automated file processing, scheduled tasks, and microservices where execution times are short (maximum 15 minutes per run).

5. S3 (Simple Storage Service)

Infinite Object Storage
S3 is designed to store and retrieve any amount of data from anywhere on the web. Unlike a traditional file system with folders, S3 stores data as objects (the file + metadata) inside buckets (globally unique top-level containers).
• Key Features:
	• Durability: Engineered for 99.999999999% (11 nines) of durability by automatically replicating data across multiple physical facilities.
	• Storage Classes: Tiered pricing based on access frequency—such as S3 Standard (frequent access), S3 Intelligent-Tiering (automatic cost optimization), and S3 Glacier (low-cost long-term archiving).
	• Static Hosting: Can directly host static websites (HTML, CSS, JavaScript) without needing a web server.
• Best For: Media files, backups, data lakes, logs, and static website assets.

How They Work Together (Real-World Example)

Imagine building a photo-sharing application:

Step	Service Used	What Happens
1. Network Setup	VPC	You create a VPC with a public subnet for your web server and a private subnet for backend processing.
2. Hosting the App	EC2	You launch a Linux server inside your public subnet to host your website's backend API.
3. Uploading Photos	S3	When a user uploads a profile picture, your EC2 app saves the raw image directly into an S3 bucket.
4. Resizing Photos	Lambda	The S3 upload automatically triggers a Lambda function that creates a smaller thumbnail version of the photo.
5. Security & Access	IAM	You attach an IAM Role to your EC2 instance and Lambda function granting them permission to read/write to that specific S3 bucket.
