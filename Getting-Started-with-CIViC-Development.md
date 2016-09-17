Developers interested in contributing to the CIViC codebase will need to set up an environment for examining the effect of any changes made to the code. This guide details covers getting started on development quickly, from setting up your development environment to submitting your code through GitHub.

##Set up development environment
###Boot up and connect to an AWS instance
####Creating a new AWS instance from the CIViC AMI
1. Log into the AWS [EC2 management console](https://us-west-2.console.aws.amazon.com/ec2/v2/home?region=us-west-2)
2. Navigate to the us-west-2 (Oregon) subdomain
3. Search for the civic_dev_v2 AMI (put AMI # here once finalized)
4. Right-click on the civic_dev_v2 AMI and select `Launch`
5. The recommended configuration follows, with unmentioned attributes left at defaults:  

   **Configuration**

   Type|Tag|Security Group  
   ---|---|---  
   t2.micro|Name=civic_[username]|See **Security** table  
   **Security**

   Type | Protocol | Port Range | Source
   ---|---|---|---
   SSH|TCP|22|0.0.0.0/0
   Custom TCP Rule|TCP|3000-3001|0.0.0.0/0
6. Create or select an existing SSH key. See the [Amazon documentation](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-key-pairs.html) for more information on this subject
7. Launch instance

####Log into your AWS EC2 instance
1. Navigate to the [`instances` page](https://us-west-2.console.aws.amazon.com/ec2/v2/home?region=us-west-2#Instances:sort=tag:Name) on the EC2 management console
2. Locate the instance with the name tag designated in step 5 of [**Creating a new AWS instance from the CIViC AMI**](#creating-a-new-aws-instance-from-the-civic-ami)
3. Check if the instance state is `running`
 * If the state is `stopped`, right-click on the instance and select `Instance State -> Start`
 * Move on to step 4 once the instance state is `running`
4. Select the instance and copy the `Public IP` listed in the instance description at the bottom of the page
5. Open a terminal (or ssh client software, such as PuTTY) and connect using the following:

   **ssh credentials**

   attribute | value
   ---|---
   username|ubuntu
   ssh key|private key from step 6 [above](#creating-a-new-aws-instance-from-the-civic-ami)
   ip address|`Public IP` from step 4 of this section


###Configure git repos
  fork github repos
  globals
  add remotes
  ssh keys (optional)
###Launch services
  screen
  civic server
  civic client
##Contribute code to 
  live changes
  pushing to personal remote
  pull requests
  issue tracker
