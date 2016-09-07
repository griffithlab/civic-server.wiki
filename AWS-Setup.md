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
The following steps follow the steps of the Amazon instance creation wizard in the EC2 management console.

1. Select the `AMIs` submenu on the EC2 console (left toolbar, under `Images`). Search Public images for `AMI ID : ami-20be7540`. Right click on the result from this search and select `Launch`.
