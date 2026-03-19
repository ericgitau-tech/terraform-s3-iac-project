<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Create S3 Buckets with Terraform

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-devops-terraform1)

**Author:** Eric Gitau  
**Email:** gitaueric09@gmail.com

---

![Image](http://learn.nextwork.org/inspired_purple_vibrant_plum/uploads/aws-devops-terraform1_9i0j1k2l)

---

## Introducing Today's Project!

In this project, I demonstrated how to use Terraform to provision an Amazon S3 bucket by first installing and configuring the Terraform CLI on my local Windows environment, ensuring it was properly added to the system path and accessible via the terminal. I initialized the working directory, created a Terraform configuration file defining the S3 bucket resource, and troubleshot installation and execution issues encountered during setup. After validating the configuration, I successfully executed the Terraform workflow using terraform init, terraform plan, and terraform apply to deploy the S3 bucket, confirming that the infrastructure was created as expected.

### Tools and concepts

The services I used in this project included Amazon S3, AWS IAM, Terraform, and the AWS CLI. Key concepts I learned include Infrastructure as Code (IaC), creating and structuring configuration files, modularity of code, using provider plugins, managing state files, and understanding the purpose of lock files in Terraform. These concepts helped me automate infrastructure provisioning and maintain a clear, organized workflow.


### Project reflection

This project took me approximately a 2 hours to complete. The most challenging part was setting up the AWS CLI and configuring the access keys correctly so that Terraform could authenticate with my AWS account. It was most rewarding to successfully provision the S3 bucket, apply custom configurations like tags, and upload an object, seeing my infrastructure changes reflected accurately in the AWS console.


I chose to do this project today because I wanted to gain hands-on experience with Terraform and learn how to automate AWS infrastructure using code. Something that would make learning with NextWork even better is having more step-by-step visual guides or screenshots to follow along, which would make it easier to understand each stage of the process.


---

## Introducing Terraform

Terraform is a tool for managing my IT resourses using code. I use Terraform to process a configuration file I have prepared that detailes the desired state

Terraform is one of the most popular tools used for Infrastructure as Code (IaC), a practice that allows engineers to manage and provision IT infrastructure using code rather than manually configuring resources through the console or running individual commands in the CLI, thereby automating the deployment process and ensuring consistency, scalability, and repeatability across environments.


Terraform uses configuration files to define the desired state of infrastructure, with *main.tf* serving as the primary configuration file where resources are declared and described so that Terraform can provision and manage them accordingly.


![Image](http://learn.nextwork.org/inspired_purple_vibrant_plum/uploads/aws-devops-terraform1_9i0j1k2l)

---

## Configuration files

The Terraform configuration is structured in blocks of code, which makes it easier to organize and manage different parts of the *main.tf* file independently; this approach allows updates to be made to specific sections without affecting others and also supports effective team collaboration by enabling multiple people to work on different components simultaneously.


### My main.tf configuration has three blocks

The first block specifies that AWS is the provider for the infrastructure, the second block provisions an Amazon S3 bucket and assigns it a unique name, and the third block manages the bucket’s permissions by configuring it to block all public access.


![Image](http://learn.nextwork.org/inspired_purple_vibrant_plum/uploads/aws-devops-terraform1_ljvh9876)

---

## Customizing my S3 Bucket

For my project extension, I visited the official Terraform documentation to explore ways to customize my S3 bucket configuration. The documentation provides example configurations, lists all available resource parameters, and explains their usage rules, helping me understand how to modify and enhance my infrastructure safely and effectively.


I chose to customize my S3 bucket by adding tags, which allow me to easily identify the project associated with the bucket later on. After launching the bucket, I can verify the customization by checking the "Tags" panel in the S3 console for the bucket.


![Image](http://learn.nextwork.org/inspired_purple_vibrant_plum/uploads/aws-devops-terraform1_ffe757cd3)

---

## Terraform commands

I ran `terraform init` to initialize Terraform, which set up the working directory, installed the necessary plugins such as the AWS provider and prepared the environment to manage and provision the S3 bucket.


Next, I ran terraform plan to compare the resources defined in main.tf with the current state of my infrastructure. This command generated an execution plan, showing how applying the configuration would impact my infrastructure, such as creating new resources or making changes.

![Image](http://learn.nextwork.org/inspired_purple_vibrant_plum/uploads/aws-devops-terraform1_3g4h5i6j)

---

## AWS CLI and Access Keys

When I attempted to run `terraform plan`, I encountered an error stating that no valid credentials were found because my local terminal had not yet been configured with AWS credentials. This setup is required in order to authenticate and use the AWS provider plugin successfully.


To resolve the error, I first installed the AWS CLI, which is a command-line tool that allows me to interact with my AWS environment and infrastructure. Instead of using the AWS Management Console, the CLI enables me to perform the same operations by running text-based commands from my terminal.


I set up AWS access keys to enable authentication to my AWS account from the CLI on my local computer. After providing the Access Key ID and Secret Access Key through the `aws configure` command, my terminal was successfully configured with the necessary AWS credentials required for Terraform to interact with AWS.


![Image](http://learn.nextwork.org/inspired_purple_vibrant_plum/uploads/aws-devops-terraform1_7j8k9l0m)

---

## Lanching the S3 Bucket

I ran `terraform apply` to execute the planned changes and provision the infrastructure. The output showed how the execution plan would affect my AWS account, indicating that two resources would be created: an S3 bucket and its associated permission settings.


The sequence of running `terraform init`, `terraform plan`, and `terraform apply` is crucial because I needed to initialize Terraform first to set up the working directory and install required providers before making any comparisons between *main.tf* and my current infrastructure or connecting to AWS in the first place.


![Image](http://learn.nextwork.org/inspired_purple_vibrant_plum/uploads/aws-devops-terraform1_1q2w3e4r)

---

## Uploading an S3 Object

I created a new resource block to upload an image called *image.png* into the S3 bucket, configuring it so that the file is uploaded directly to the root of the bucket without being placed in a subfolder.


I ran `terraform apply` again after updating my Terraform configuration file, as Terraform needed to review and compare the changes with the current infrastructure; this time, the execution plan showed that only one additional resource—the uploaded image—would be created.


To validate that my configuration update was successful, I checked the S3 bucket and confirmed that the new image had been uploaded. I also downloaded the image back to my computer and verified that it matched the original file I had uploaded.


![Image](http://learn.nextwork.org/inspired_purple_vibrant_plum/uploads/aws-devops-terraform1_9o0p1a2s)

---

---
