# Overview

## AWS Components

Quandis leverages the following AWS components to host QBO3 websites.
* [EC2 Instances](https://aws.amazon.com/ec2/)
* [Auto Scaling Groups](https://docs.aws.amazon.com/autoscaling/ec2/userguide/AutoScalingGroup.html)
* [Launch Configurations](https://docs.aws.amazon.com/autoscaling/ec2/userguide/LaunchConfiguration.html)
* [AWS Machine Images](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html) (AMIs)
* [Elastic Load Balancers](https://aws.amazon.com/elasticloadbalancing/) (ELBs)

All QBO3 web and application servers in AWS are [EC2 Instances](https://aws.amazon.com/ec2/).

EC2 Instances are instantiated by [AWS Auto Scaling Groups](https://docs.aws.amazon.com/autoscaling/ec2/userguide/AutoScalingGroup.html).

Auto Scaling groups are updated by creating a new [AWS Launch Configuration](https://docs.aws.amazon.com/autoscaling/ec2/userguide/LaunchConfiguration.html).

Launch Configurations are based on an [AWS Machine Image](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html) (AMI).

When an environment is to be updated, Quandis creates a new AMI of a Release box. A Release box is a single EC2 Instance that receives code deploys, and hosts a bare bones testing web site. 

The AMI is then used to create a new Launch Configuration.

The Launch Configuration is then assigned to an existing Auto Scaling Group.

When the Auto Scaling group is updated with a new Launch Configuration, the Auto Scaling Group instantiates new EC2 Instances based on the Launch Configuration, and retires the previous EC2 Instances.

Auto Scaling Groups are assigned to an [AWS Elastic Load Balancer](https://aws.amazon.com/elasticloadbalancing/) (ELB).


## Azure Devops deployments
The automated deploy process from Azure Devops to AWS consists of two patterns:

1. Deploying source code to a Release box
2. Promoting an Image of the Release box (AMI) to any upstream environments, such as UAT or PROD.

Quandis currently utilizes [Azure DevOps Release Pipelines](https://docs.microsoft.com/en-us/azure/devops/pipelines/release/?view=azure-devops) to implement these patterns.

These images demonstrate a sample deploy and promotion process:
![image.png](/.attachments/image-112bae7e-57a6-460e-9169-2f4c53495e7a.png)

![image.png](/.attachments/image-bf91ded9-aae7-4f9e-b479-1e520653802c.png)

![image.png](/.attachments/image-e63c4ac6-f123-4c81-8227-48eeffc957c5.png)

![image.png](/.attachments/image-ed125fce-cecb-44a5-8dba-ea32c6d60423.png)

We will now examine each of these Stages in detail.

# Deploy to a Release box

The first stage is 'Deploy To Dev': ![image.png](/.attachments/image-3a25b496-9edd-4458-a669-3cc3f67a6e75.png)

This Stage retrieves source code and other artifacts that result from Azure Devops Build Pipelines. This data is stored in [Artifacts](https://docs.microsoft.com/en-us/azure/devops/pipelines/artifacts/build-artifacts?view=azure-devops&tabs=classic) that can be referenced by Release Pipelines. 

These artifacts are then deployed to an existing Release server. A Release server is an single AWS EC2 Instance web server. It is intended to provide the simplest configuration required to run a QBO3 website, and allow for configuration testing prior to promotion to upstream environments. When the time for promotion comes, the Release server is imaged, and any EC2 Instances for upstream environments are clones of the Release server, based on the Image.

# Promote to UAT and PROD environments