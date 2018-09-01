

* Create an AWS account and set up the payment system. This is the root account for AWS.

* Create an AWS user (or users) from within the root account. (https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html#id_users_create_console). 

* Login to the AWS user account using the console.

* Create Access Keys: To create a new Access Key pair for an IAM user, open the IAM console (https://console.aws.amazon.com/iam) or look for IAM under Services - Security, Identity & Compliance on your console home page). Click Users in the Details pane, click the appropriate IAM user, and then click Create Access Key on the Security Credentials tab. You can save the access keys anywhere (I save it in my .ssh folder). Access keys are sort of pair of login and password that are required to start an instance.
  * On Linux, change the permission to read only using “chmod 400 path/to/access_key.csv”
  * On Windows, ...

* Create an ssh Key Pair. For this, go to the EC2 console (https://console.aws.amazon.com/ec2) or look for EC2 under Services - Compute on your console home page). On the left, click on Key Pairs under Network & Security and then use the Create Key Pair button. Save the key pair in your ~/.ssh folder and change the permissions to read only using “chmod 400 ~/.ssh/key_pair.pem”. This ssh Key Pair is different than the above Access Keys. The ssh Key Pair is used to ssh into a running instance while Access Keys are required to create an instance.

* Increase the limit of the number of instances you can create of type p2.xlarge. p2.xlarge is the basic instance type that has the GPU useful for APT backend computations. Its cost is 0.9$/hr. Go to the EC2 console, use the Limits option on the left and request a limit increase for p2.xlarge. My suggestion is to increase the limit to at least 2 instances, so that you can run stuff on one instance and test on the other instance. This step usually takes a day or so because Amazon does verifications. You can, however, continue with the rest of the set up. 

* Install the AWS CLI (https://docs.aws.amazon.com/cli/latest/userguide/installing.html)

* Configure the AWS CLI (https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html#cli-quick-configuration). This is where you’ll need to enter the Access Keys. (For JRC users, the default region is us-east-1, Northern Virginia). Chose the default output format as json.

* Check your CLI setup using “aws ec2 describe-regions --output table”. The output should be:
```
----------------------------------------------------------
|                     DescribeRegions                    |
+--------------------------------------------------------+
||                        Regions                       ||
|+-----------------------------------+------------------+|
||             Endpoint              |   RegionName     ||
|+-----------------------------------+------------------+|
||  ec2.ap-south-1.amazonaws.com     |  ap-south-1      ||
||  ec2.eu-west-3.amazonaws.com      |  eu-west-3       ||
||  ec2.eu-west-2.amazonaws.com      |  eu-west-2       ||
```

* Create a security group: The security group defines the basic firewall for the instance that will be launched using the CLI. Below we create a security group “apt_dl” which allows instances to accept ssh connections from any IP address. 
**Important:** Currently you must name your security group "apt_dl" as APT will expect this naming!
```
$ aws ec2 create-security-group --group-name apt_dl --description "Basic security group for APT deep learning"
{
    "GroupId": "sg-b018ced5"
}
$ aws ec2 authorize-security-group-ingress --group-name apt_dl --protocol tcp --port 22 --cidr 0.0.0.0/0
```

Once the limits on the number of instances is increased, check that you can launch and ssh into an instance using the EC2 console. For this, use the Launch Instance button on your EC2 console page. For testing, use the Ubuntu AMI, p2.xlarge instance type and the ssh key pair that you generated earlier. After launching, go to the EC2 console and use the Instances option to see the information about your instances. If you select the recently launched instance in the table, you’ll see all the information regarding this instance in particular its Public DNS name as well as its IP address. Use the IP address to ssh into the machine using “ssh -i ~/.ssh/key_pair ubuntu@IPaddress”. Once you are done with ssh and ready to kill the instance, use the Actions button at the top of the instances page, to Terminate the machine from the Instance State menu. 
