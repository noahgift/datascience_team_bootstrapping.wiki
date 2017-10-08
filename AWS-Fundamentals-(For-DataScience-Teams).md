# Initial Account Setup

* Use Free Tier:  https://aws.amazon.com/free/
* Create Billing Alert (say 5 dollars):  http://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-alarms.html
* Create Admin Group in IAM (and give admin permissions):  https://console.aws.amazon.com/iam/home?region=us-east-1#/groups
* Create a user and add user to admin
* Typically log into console of admin user and use API keys of admin user for development, not root account

### Setup Demo

### Gotchas

* Don't check root API keys into Github, or ANY API keys.  Within minutes to hours someone will start mining bitcoins from your account.

# Services Overview

### EC2

Reference:  https://aws.amazon.com/ec2/.  

Elastic Compute Cloud typically is used in three ways:

* On Demand:  Pay as you go, billed by the second.
* Spot Instance:  You can save up to 90% of on demand price, and are billed by the second.
* Reserved instances:  You can up to 75% if you do a 1-3 year commitment.  Great if you know you need a resource running 24/7.

#### Tips

* For Data Science teams, it is recommended to use Spot Instances as much as possible.
* Spot instances can be used for as little as one penny for an hour (and they are billed by the second as of Oct. 3rd, 2017):  https://aws.amazon.com/about-aws/whats-new/2017/10/announcing-amazon-ec2-per-second-billing/
* There are some useful tools for spot instances in this repo:  https://github.com/noahgift/spot_price_machine_learning

### Spot Instance Demo
* Launch Instance From Console
* Launch From Command-line
* Show spot instance cluster recommender





