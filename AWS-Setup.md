#Configuring your own CIViC dev AMI
============
This is a step-by-step guide to configuring a CIViC development [EC2 instance](https://en.wikipedia.org/wiki/Amazon_Elastic_Compute_Cloud) on Amazon Web Services (AWS). While we currently provide an [AMI](https://en.wikipedia.org/wiki/Amazon_Machine_Image) for the purpose of developing CIViC, this page provides developers with detailed knowledge of how that AMI was configured. This guide assumes familiarity with the AWS EC2 console. For more information about the console and setting up an account, please see the getting started guide.

##Initial AMI selection
We selected the Canonical Ubuntu image ami-20be7540. This image was selected from [Canonical's AMI locator tool](https://cloud-images.ubuntu.com/locator/ec2/) for the following characteristics:

Attribute | Value
--- | ---
Zone | us-west-2
Version | 14.04 LTS
Architecture | amd64
Instance type | hvm:ebs
Release | August, 2016

##Configuring an initial EC2 instance
The following steps follow the steps of the Amazon instance creation wizard in the EC2 management console. The image in step 1 is only available in us-west-2 (Oregon), please ensure that your console is searching the correct region (top toolbar, right).

1. **Select an AMI:** Select the `AMIs` submenu on the EC2 console (left toolbar, under `Images`). Search Public images for `AMI ID : ami-20be7540`. Right click on the result from this search and select `Launch`.
2. **Choose an instance type:** Choose the `t2.medium` instance type. _Note: this instance type is only needed for installing and configuring the AMI. Once the AMI has been created, subsequent instances used for CIViC development may be of type_ `t2.micro`.
3. **Configure Instance Details:** The default values on this page may be used. `Protect against accidental termination` is a recommended, but not necessary, option to select.
4. **Add Storage:** Only a root volume is necessary. The default values of `8GiB` and `Magnetic` are recommended.
5. **Tag Instance:** Add labels to your instance. [See the Amazon documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/Using_Tags.html?icmpid=docs_ec2_console) for more information about tagging EC2 resources.
6. **Configure Security Group:** Create or select a security group with the following inbound rules:

   Type | Protocol | Port Range | Source
   ---|---|---|---
   SSH|TCP|22|0.0.0.0/0
   Custom TCP Rule|TCP|3000-3001|0.0.0.0/0
7. **Select a key pair for access:** Select an existing key pair or create a new one. See the [Amazon documentation](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html) for more information on this subject.

##Update instance and install Debian packages
After [configuring and initializing the instance](#configuring-an-initial-ec2-instance)