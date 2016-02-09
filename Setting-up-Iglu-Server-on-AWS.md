<a name="top" />

*This documentation refers to a version of Iglu which has not yet been publically released.*

## Contents

- 1. [Overview](#overview)
- 2. [RDS setup part 1](#rds-setup)
  - 2.1. [Create a security group](#rds-sg)
  - 2.2. [Create an RDS instance](#rds-instance)
- 3. [ElasticBeanstalk setup](#ebs-setup)
  - 3.1. [Download the Iglu Server jar](#download-fatjar)
  - 3.2. [Create the Beanstalk application](#beanstalk-app)
  - 3.3. [Configure Elastic Beanstalk with the RDS details](#beanstalk-rds)
- 4. [RDS setup part 2](#final-setup)
  - 4.1. [Upload a superuser API key](#rds-superuser-key)
  - 4.2. [Tighten RDS security permissions](#tighten-rds-perms)
- 5. [Testing](#testing)
  - 5.1 [Getting a schema](#test-get)
  - 5.2 [Adding a schema](#test-put)

<a name="overview" />
## 1. Overview

This is a guide to deploying an Iglu Server on Amazon Web Services using:

* Amazon RDS
* Elastic Beanstalk

[Back to top](#top)

<a name="rds-setup" />
## 2. RDS setup part 1

<a name="rds-sg" />
### 2.1 Create a security group

In the EC2 UI, click on "Security Groups" in the column on the left.

Choose "Create Security Group". The name and description of this security group can be anything. You can choose to put it in any VPC, but for this guide we will assume you are using the default VPC.

Add a new rule to the security group with these parameters:

* Direction: Inbound
* Type: PostgresSQL  
* Protocol: TCP  
* Port Range: 5432  
* Source: 0.0.0.0/0

We will make this security group less permissive later, once we know which sources to whitelist and no longer need to manually insert the initial super API key.

[Back to top](#top)

<a name="rds-instance" />
### 2.2 Create an RDS instance

In the RDS UI, choose "Launch a DB Instance". Select "PostgresSQL" as the instance engine.

Enable Multi-AZ Deployment if you are planning to use Iglu in production.

Set DB Engine Version to 9.4.4. Choose the DB Instance Class according to your expected load.

Set the DB Instance Identifier, Master Username and Master Password to strings of your choice. __Make a note__ of these choices as you will need them when configuring the application in ElasticBeanstalk.

On the next screen, Configure Advanced Settings, leave Publicly Accessible as Yes.

[Back to top](#top)

<a name="ebs-setup" />
## 3. ElasticBeanstalk setup

<a name="download-fatjar" />
### 3.1 Download the Iglu Server jar

* Download the latest copy of our Iglu Server as listed on our [[Hosted artifacts]] wiki page
* Unzip the fatjar

[Back to top](#top)

<a name="beanstalk-app" />
### 3.2 Create the Beanstalk application

In the Beanstalk UI, click the Create New Application button top-right, which will launch a wizard taking you through the following screens:

#### 3.2.1 Application Info

Enter the Application Name and Description.

#### 3.2.2 New Environment

Click the Create web server button under "Web Server Environment".

#### 3.2.3 Environment Type

* Set "Predefined configuration" to "Java"
* If you want to use Iglu in production, leave "Environment type" as "Load balancing, auto scaling", otherwise switch to "Singel instance"

#### 3.2.4 Application Version

For "Source", choose "Upload your own", then select the "Choose file"/"Browse" button and select your local copy of the Iglu Server fatjar.

#### 3.2.5 Environment Information

Change the Environment Information fields if you want to.

#### 3.2.6 Additional Resources

You don't need to make any changes here - we have already created our RDS database instance, so leave that option unchecked.

#### 3.2.7 Configuration Details

You can customize these settings. Choose an instance type appropriate to the level of load you expect. Set an EC2 key pair if you want to be able to login to your instances.

#### 3.2.8 Environment Tags

Set any tags you want here.

#### 3.2.9 Permissions

You don't need to make any changes here.

#### 3.2.10 Review

Finally, select "Launch" to launch the application.

<a name="beanstalk-rds" />
### 3.3 Configure Elastic Beanstalk with the RDS details

**In the Beanstalk UI sidebar for your environment, wait until you see a Red status of "Degraded" before proceeding. Don't worry about "Degraded" - it simply means that the Iglu Server can't start because it cannot access the RDS database yet.**

Now select "Configuration" and edit the "Software Configuration" settings.

Under "Environment Properties", add the following environment properties:

* `RDS_DB_NAME`: the name of your RDS database
* `RDS_USERNAME`: the username for your RDS database
* `RDS_PASSWORD`: the password for your RDS database
* `RDS_HOSTNAME`: the endpoint for your RDS database, without the `:port` on the end
* `RDS_PORT`: the port for your RDS database, probably 5432

__Wait__ for the deployment to finish before continuing.

[Back to top](#top)

<a name="final-setup" />
## 4. RDS setup part 2

<a name="rds-superuser-key" />
### 4.1 Upload a superuser API key to the database

On initial boot, Iglu Server initializes a `apikeys` table in your associated RDS database. We now need to add a superuser API key into this table.

First randomly generate a UUID to use as your superuser API key. You can use the [uuidgen](http://man7.org/linux/man-pages/man1/uuidgen.1.html) program for this:

```bash
$ uuidgen
ED55F8AD-B657-4637-908D-124D3A7A25A7
```

Connect to the database:

```bash
psql $RDS_DB_NAME --host=$RDS_HOST --port=5432 --user=$RDS_USERNAME
```

Insert your password when prompted. Then execute the following command:

```sql
INSERT INTO apikeys (uid, vendor_prefix, permission, createdat) VALUES ('ED55F8AD-B657-4637-908D-124D3A7A25A7','.','super',current_timestamp);
```

You can now disconnect.

[Back to top](#top)

<a name="tighten-rds" />
### 4.2 Tighten RDS security permissions

Edit the security group you originally created to only allow access from the ElasticBeanstalk cluster. To do this, go to the EC2 console and find the security group for an instance in your Beanstalk cluster and note its security group. Then edit the RDS security group, changing the Source from "0.0.0.0/0" to the id of the EC2 security group.

[Back to top](#top)
