<a name="top" />

*This documentation refers to a version of Iglu which has not yet been publically released.*

## Contents

- 1. [Overview](#overview)
- 2. [Get the Iglu Server jar](#retrieve-fatjar)
- 3. [RDS Setup](#rds-setup)
  - 3.1. [Security Group](#rds-sg)
  - 3.2. [Create instance](#rds-instance)
- 4. [ElasticBeanstalk Setup](#ebs-setup)
- 5. [Final Setup](#final-setup)

<a name="overview" />
## 1. Overview

This is a guide to deploying an Iglu Server on Amazon Web Services using:

* Amazon RDS
* Elastic Beanstalk

[Back to top](#top)

<a name="retrieve-fatjar" />
## 2. Get the Iglu Server jar

* Download the latest copy of our Iglu Server as listed on our [[Hosted artifacts]] wiki page
* Extract the fatjar

Alternatively you can build the jar from the source. In the Iglu repository, navigate to the `2-repositories/scala-repo-server` directory and run `./create-beanstalk-jar.sh`. This will create a file called "iglu-server.jar" in the working directory.

[Back to top](#top)

<a name="rds-setup" />
## RDS Setup

<a name="rds-sg" />
### Create the security group for the RDS instance

In the EC2 UI, click on "Security Groups" in the column on the left. Choose "Create Security Group". The name and description of this security group can be anything. You can choose to put it in any VPC, but for this guide we will assume you are using the default VPC.

Add a new rule to the security group with these parameters:

* Direction: Inbound
* Type: PostgresSQL  
* Protocol: TCP  
* Port Range: 5432  
* Source: 0.0.0.0/0

We will make this security group less permissive later, once we know which sources to whitelist and no longer need to manually insert the initial super API key.

[Back to top](#top)

<a name="rds-instance" />
### Create the RDS instance

In the RDS UI, choose "Launch a DB Instance". Select "PostgresSQL" as the instance engine.

Enable Multi-AZ Deployment if you are planning to use Iglu in production.

Set DB Engine Version to 9.4.4. Choose the DB Instance Class according to your expected load.

Set the DB Instance Identifier, Master Username and Master Password to strings of your choice. __Make a note__ of these choices as you will need them when configuring the application in ElasticBeanstalk.

[Back to top](#top)

<a name="ebs-setup" />
## ElasticBeanstalk Setup

In the Beanstalk UI, select Create New Application.
Set the Application Name and Description.

#### New Environment

Choose "Web Server Environment".

#### Environment Type

Set "Predefined configuration" to "Java".
If you want to use Iglu in production, change "Environment type" to "Load balancing, auto scaling".

#### Application Version

For "Source", choose "Upload your own", select the "Choose file"/"Browse" button and select your local copy of the Iglu Server fatjar.

#### Environment Information

Change the Environment Information fields if you want to.

#### Additional Resources

You don't need to make any changes here.

#### Configuration Details

You can customize these settings. Set an EC2 key pair if you want to be able to login to your instances.

#### Environment Tags

Set any tags you want here.

#### Permissions

You don't need to make any changes here.

Finally, select "Launch" to launch the application.

[Back to top](#top)

<a name="final-setup" />
## Configure Elastic Beanstalk with the RDS details

In the Beanstalk UI sidebar for your environment, select "Configuration" and edit the "Software Configuration" settings.

Set the following environment properties:

* RDS_DB_NAME: the name of your RDS database
* RDS_USERNAME: the username for your RDS database
* RDS_PASSWORD: the password for your RDS database
* RDS_HOSTNAME: the endpoint for your RDS database, without the `:port` on the end
* RDS_PORT: the port for your RDS database, probably 5432

__Wait__ for the deployment to finish before continuing.

#### Manually upload a super API key to the database

First randomly generate a UUID to use as your super API key. You can use the [uuidgen](http://man7.org/linux/man-pages/man1/uuidgen.1.html) program for this, or you can use the following command:

```
< /dev/urandom |
tr -dc '0-9a-f' |
fold -w 32 |
head -n 1 |
sed 's/\(.\{8\}\)\(.\{4\}\)\(.\{4\}\)\(.\{4\}\)\(.\{12\}\)/\1-\2-\3-\4-\5/'
```

Connect to the database:

```
psql --dbname=RDS_DB_NAME --host=RDS_HOST --port=5432 --user=RDS_USERNAME
```

Insert your password when prompted. Then execute the following command:

```
INSERT INTO apikeys (uid, vendor_prefix, permission, createdat) VALUES ('$YOUR_UUID','.','super',current_timestamp);
```

You can now disconnect.

#### Tighten RDS security permissions

Edit the security group you originally created to only allow access from the ElasticBeanstalk cluster. To do this, go to the EC2 console and find the security group for an instance in your Beanstalk cluster and note its security group. Then edit the RDS security group, changing the Source from "0.0.0.0/0" to the id of the EC2 security group.

[Back to top](#top)
