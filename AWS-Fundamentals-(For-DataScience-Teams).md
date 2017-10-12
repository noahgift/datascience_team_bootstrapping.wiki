# Initial Account Setup

* Use Free Tier:  https://aws.amazon.com/free/
* Create Billing Alert (say 5 dollars):  http://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-alarms.html
* Create Admin Group in IAM (and give admin permissions):  https://console.aws.amazon.com/iam/home?region=us-east-1#/groups
* Create a user and add user to admin
* Typically log into console of admin user and use API keys of admin user for development, not root account

### Setup Demo

### Gotchas

* Don't check root API keys into Github, or ANY API keys.  Within minutes to hours someone will start mining bitcoins from your account.

* Don't get burned by cost overruns, setup billing alerts immediately.

# Services Overview

### EC2

Reference:  https://aws.amazon.com/ec2/.  

Elastic Compute Cloud typically is used in three ways:

* On Demand:  Pay as you go, billed by the second.
* Spot Instance:  You can save up to 90% of on demand price, and are billed by the second.
* Reserved instances:  You can up to 75% if you do a 1-3 year commitment.  Great if you know you need a resource running 24/7.

### Use Terminal to Create and Connect to an Instance
1. Install the AWS Command Line Interface  http://docs.aws.amazon.com/cli/latest/userguide/awscli-install-windows.html

2. Create an user account, get AWS Access Key ID and AWS Secret Access Key, use $ aws configure to connect to your account
http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html

3. Create a security group
* $ aws ec2 create-security-group --group-name devenv-sg --description "security group for development environment in EC2"
* The group-name is "devenv-sg" here, you can change it into any name you like. So as the description. 
* The terminal will return something like {"GroupId": "sg-bdc8bddb"}. We will use this group id later.

4. Add a rule for the security group that allows incoming traffic
* $ aws ec2 authorize-security-group-ingress --group-name devenv-sg --protocol tcp --port 22 --cidr 0.0.0.0/0
* The group-name should be the same as what you set in step 3.
(I have no idea how to set the cidr to something other than 0.0.0.0/0)

5. Create a key pair, which allows you to connect to the instance
* $ aws ec2 create-key-pair --key-name devenv-key --query "KeyMaterial" --output text > C:\Users\yiqin\Dropbox\UCD\AWS\devenv-key.pem
* The key-name here is " devenv-key", you can change it to whatever you like. 
*　The output path should be somewhere you can find. The "devenv-key.pem" file will download to that path, and will be used later.

6. Launch the instance
* $ aws ec2 run-instances --image-id ami-02eada62 --security-group-ids sg-bdc8bddb --count 1 --instance-type t2.micro --key-name devenv-key --query “Instances[0].InstanceId”
* For --image-id ami-02eada62, "ami-02eada62" is the Amazon Machine Image (AMI) that Amazon EC2 uses. If you want to launch the instance manually, you can find the machine after clicking "launch instance" under "Instances". 
* For --security-group-ids sg-bdc8bddb, use the group id we get from step 3.
* For --instance-type t2.micro, different type different price, try to use a cheaper one.
* For --key-name devenv-key, use the key name you created in step 5. 
* For --query “Instances[0].InstanceId”, it ask for returning the instance id. 
* Something like "i-0a900d45e0def23c6" will be returned. This id will be used in next step.

7. Retrieve the public IP address that you will use to connect to the instance
* $ aws ec2 describe-instances --instance-ids "i-0a900d45e0def23c6" --query "Reservations[0].Instances[0].PublicIpAddress"
* Use the instance id you get from step 6. Something like "54.153.20.57" will be returned. 

8. Download putty.exe and puttygen.exe from https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
* Open puttygen.exe, click “Load”, open the "devenv-key.pem" file from step 5. Click save private key, so that you convert your private key to a “.ppk” file.
* Open putty.exe. Enter the public IP address of the instance in the Host Name field.
* Click Connect > Data, enter “ec2-user” into username.
* Click Connection > SSH > Auth, and click Browse to select your “.ppk” file, then click Open to connect.
* Play with your instance, use “halt” to stop the instance. 

#### Tips

* For Data Science teams, it is recommended to use Spot Instances as much as possible.
* Spot instances can be used for as little as one penny for an hour (and they are billed by the second as of Oct. 3rd, 2017):  https://aws.amazon.com/about-aws/whats-new/2017/10/announcing-amazon-ec2-per-second-billing/
* There are some useful tools for spot instances in this repo:  https://github.com/noahgift/spot_price_machine_learning
* You can also create your own AMIS (preconfigured machine) by launching instance, configuring it and snapshotting it.
* You can also use docker to provision spot instance state:  https://peteris.rocks/blog/persisting-state-between-aws-ec2-spot-instances/
* You can also use EFS to provision state.
* You can also use AWS Code Pipeline to deploy code to S3 and use on Spot Instances

# Example of running code on spot instance launch:

```bash
    cmds = """
        #cloud-config
        runcmd:
         - echo "halt" | at now + {duration} min
         - wget https://www.python.org/ftp/python/3.6.2/Python-3.6.2.tgz
         - tar zxvf Python-3.6.2.tgz
         - yum install -y gcc readline-devel sqlite-devel zlib-devel openssl-devel
         - cd Python-3.6.2
         - ./configure --with-ensurepip=install && make install
         - cd ..
         - aws s3 cp s3://pragai-aws/master master --recursive && cd master
         - make setup
         - source ~/.pragia-aws/bin/activate && make install
         - ~/.pragia-aws/bin/python spot-price-ml.py describe > prices.txt
         - aws s3 cp prices.txt s3://spot-jobs-output
    """.format(duration=duration)
    return cmds
```


### Spot Instance Demo

* Launch Instance From Console
* Launch From Command-line
* Show spot instance cluster recommender

### VPC

Reference:  https://aws.amazon.com/vpc/
Virtual Private Cloud allows secure virtual networking between instances and between instances and outside world.

Security Groups inside VPC allow configuration of rules for inbound and outbound access:  https://console.aws.amazon.com/ec2/v2/home?region=us-east-1#SecurityGroups:sort=groupId

#### VPC Demo

* Show security group configurations

#### Tips

* Creating a dedicated VPN Server using a micro instance is a great idea: https://aws.amazon.com/marketplace/pp/B00MI40CAE

### Attached Storage:  EBS and EFS

Two primary ways of attaching storage on AWS:  EBS (Elastic Block Storage) and EFS (Elastic File Systems).

#### EBS

* more general purpose, can be detached, snapshotted, and restored.  
* Can be striped for higher performance:  RAID 0, to get very high Disk I/O say 300K IOPS
* Each 100GB of storage gives 300 IOPS up to 3,334 size GB, which gives 10K IOPS max.
* EBS can be used for linux and windows

#### EFS

* Can automatically grow 
* Shared via NFS
* Can map across Availability Zones


Reference:  https://aws.amazon.com/efs/

* Dynamically grows and shrinks both in size and IOPS as you use it or delete data.
* exported via NFS (you don't need to managed NFS servers)
* Great place to store persistent data, say source code that spot instances attach to.


#### Note there are other types of storage as well:

* HDFS (Can be used via EMR and/or Spark)
* Instance storage (ephemeral).

### S3:  Simple Storage Service

Reference:  https://aws.amazon.com/s3/

* Nine Nines reliability:  about 31.5569 milliseconds of downtime per year on average (essentially it is always up). Further reference:  https://en.wikipedia.org/wiki/High_availability
* Very cheap:  2 cents a GB (costs constantly drop)
* Can access via console:  https://s3.console.aws.amazon.com/s3/home?region=us-east-1#
* Can access through  AWS CLI
* Can access through Python Boto 3:https://github.com/boto/boto3  
* Can be a Data Lake
* Can also serve out statically hosted websites and assets: Hugo Sites, JSON files, etc.

### Programatic Access:  Python Boto3 and AWS CLI

Two most common programatic ways to talk to AWS are via Python's Boto3 library and AWS CLI:

#### Python Boto3

Reference:  https://github.com/boto/boto3

* To get started follow quickstart guide:  https://github.com/boto/boto3#quick-start 
* To see some boto3 in action, look at this library:  https://github.com/noahgift/spot_price_machine_learning/blob/master/paws/spot_pricing_ml.py

A lot is done in 2 lines of code.
```python
  client = boto3.client('ec2', region_name=region_name)
  client.describe_spot_price_history(InstanceTypes = list(names.values()),
        ProductDescriptions = [product_description])
```

#### AWS CLI:  AWS Command Line Interface
Reference:  https://aws.amazon.com/cli/

Two flavors:  
* AWS Shell:  https://github.com/awslabs/aws-shell (In development, but worth a try)
* AWS Command Line:

Follow instructions here to setup:  http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html.

Example of listing items in a bucket:

```bash
aws --profile pragai s3 ls s3://ucdmsba
```

Example of syncing data to bucket

```bash
aws --profile pragai s3 sync --delete data s3://ucdmsba
```

# Demo S3 Sync

* change contents of data folder on desktop and sync

### AWS Code Pipeline

Reference:  https://aws.amazon.com/codepipeline/

* Very comprehensive build and deploy system.
* Recommended to use this or another build system to lint and test python code and jupyter notebooks.  
* Need to create a buildspec.yml file:

```yaml
version: 0.2

phases:
  install:
    commands:
      - echo "Upgrade Pip and install packages"
      - pip install --upgrade pip
      - make install
            # create the aws dir
      - mkdir -p ~/.aws/
      # create fake credential file
      - echo "[default]\naws_access_key_id = FakeKey\naws_secret_access_key = FakeKey\naws_session_token = FakeKey" > ~/.aws/credentials

  build:
    commands:
      - echo "Run lint and test"
      - make lint
      #- PYTHONPATH=".";make test
  post_build:
    commands:
      - echo "COPY Code TO S3"
      - rm -rf ~/.aws
      - aws s3 sync $CODEBUILD_SRC_DIR s3://pragai-aws/master --delete
```


# Demo changes to PAWS

* Change README file in pragia-aws directory

## Getting More Advanced

### AWS Lambda (Python functions, and Chalice Web Framework)

Lots of ways to run python functions (lambdas) in response to events.
1. S3 events
2. SNS events
3. Log in events

* Also can run as a serverless web framework via chalice:

https://github.com/aws/chalice#python-serverless-microframework-for-aws




### AWS SNS

Send messages and subscribe.  Lambdas can listen.

### AWS SQS

Has both Standard and FIFO Queues.  Very easy interface

### AWS Batch

Fully managed Batch job scheduling

### AWS EMR

Managed Spark jobs and Hadoop jobs

