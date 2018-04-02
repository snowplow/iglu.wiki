<a name="top" />

*This documentation refers to a version of Iglu which has not yet been publically released.*

## Contents

- 1. [Overview](#overview)
- 2. [VPC setup](#vpc-setup)
  - 2.1. [Create a VPC](#vpc-wizard)
- 3. [RDS setup part 1](#rds-setup)
  - 3.1. [Create a security group](#rds-sg)
  - 3.2. [Create an RDS instance](#rds-instance)
- 4. [Elastic Beanstalk setup](#beanstalk-setup)
  - 4.1. [Download the Iglu Server jar](#download-fatjar)
  - 4.2. [Create the Elastic Beanstalk application](#beanstalk-app)
  - 4.3. [Configure Elastic Beanstalk with the RDS details](#beanstalk-rds)
- 5. [RDS setup part 2](#final-setup)
  - 5.1. [Upload a superuser API key](#rds-superuser-key)
  - 5.2. [Tighten RDS security permissions](#tighten-rds-perms)
- 6. [Testing](#testing)
  - 6.1. [Getting a schema](#test-get)
  - 6.2. [Adding a public schema](#test-put)
  - 6.3. [Listing all public schemas](#test-list)

<a name="overview" />

## 1. Overview

This is a guide to deploying an Iglu Server on Amazon Web Services using:

* Amazon RDS
* Elastic Beanstalk

[Back to top](#top)

<a name="vpc-setup" />

## 2. VPC setup

We strongly recommend setting up both components of Iglu Server (the database and the web server) inside an Amazon VPC.

<a name="vpc-wizard" />

### 2.1 Create a VPC

Navigate to the VPC UI, click on the "Create VPC" button.

On the next screen, fill in the "Name tag". the CIDR block (e.g. `10.0.0.0/16`) and press the "Yes, Create" button in the bottom right corner. Enable DNS Hostnames on the VPC.

Make sure to write down the VPC ID as we will need to reference this later on.

Next press the "Subnets" button in the sidebar and select the "Create Subnet" button, as we will need two subnets for this tutorial.

* Set the "Name Tag" as `Public subnet 1`.
* Set the "VPC" to the VPC you just created.
* Set the availability zone to something different than the first Public Subnet.
* Set the CIDR block to `10.0.0.0/24` or similar
* Press "Yes, Create"

Repeat the above for a second subnet, this time with the CIDR block set to `10.0.1.0/24` or similar.

Next create an Internet Gateway and attach it to your VPC.

Following this press the "Route Tables" button in the sidebar.  Next you will need find the Route Table belongs to your VPC.

Once you have found the correct Route Table, select it and navigate to the "Subnet Associations" tab.

* Press the "Edit" button.
* Select both of the unassociated Subnet and then hit save.

You will also need to associate your VPC's Internet Gateway to `0.0.0.0/0` under Routes.

[Back to top](#top)

<a name="rds-setup" />

## 3. RDS setup part 1

<a name="rds-sg" />

### 3.1 Create a security group

In the EC2 UI, click on "Security Groups" in the column on the left.

Choose "Create Security Group". The name and description of this security group can be anything. Put it into the VPC you created in 2.1 Create a VPC.

Add a new Inbound rule to the security group with these parameters:

* Direction: Inbound
* Type: PostgresSQL  
* Protocol: TCP  
* Port Range: 5432  
* Source: 0.0.0.0/0

Don't add any Outbound rules.

We will make this security group less permissive later, once we know which sources to whitelist and no longer need to manually insert the initial super API key.

[Back to top](#top)

<a name="rds-instance" />

### 3.2 Create an RDS instance

In the RDS UI, choose "Launch a DB Instance". Select "PostgresSQL" as the instance engine.

Enable Multi-AZ Deployment if you are planning to use Iglu in production.

Set DB Engine Version to 9.4.4. Choose the DB Instance Class according to your expected load.

Set the DB Instance Identifier, Master Username and Master Password to strings of your choice. __Make a note__ of these choices as you will need them when configuring the application in ElasticBeanstalk.

On the next screen, Configure Advanced Settings:

* Set the VPC to the one created previously and leave Publicly Accessible as Yes
* Set the VPC Security Group(s) to the one created previously

[Back to top](#top)

<a name="beanstalk-setup" />

## 4. Elastic Beanstalk setup

<a name="download-fatjar" />

### 4.1 Download the Iglu Server jar

* Download the latest copy of our Iglu Server as listed on our [[Hosted artifacts]] wiki page
* Unzip the fatjar

[Back to top](#top)

<a name="beanstalk-app" />

### 4.2 Create the Elastic Beanstalk application

In the Elastic Beanstalk UI, click the Create New Application button top-right, which will launch a wizard taking you through the following screens:

#### 4.2.1 Application Info

Enter the Application Name and Description.

#### 4.2.2 New Environment

Click the Create web server button under "Web Server Environment".

#### 4.2.3 Environment Type

* Set "Predefined configuration" to "Java"
* If you want to use Iglu in production, leave "Environment type" as "Load balancing, auto scaling", otherwise switch to "Single instance"

#### 4.2.4 Application Version

For "Source", choose "Upload your own", then select the "Choose file"/"Browse" button and select your local copy of the Iglu Server fatjar.

#### 4.2.5 Environment Information

Change the Environment Information fields if you want to.

#### 4.2.6 Additional Resources

* We have already created our RDS database instance, so leave that option unchecked.
* Check "Create this environment inside a VPC".

#### 4.2.7 Configuration Details

You can customize these settings. Choose an instance type appropriate to the level of load you expect. Set an EC2 key pair if you want to be able to login to your instances.

#### 4.2.8 Environment Tags

Set any tags you want here.

#### 4.2.9 VPC Configuration

Select the VPC based on the ID you wrote down before.  Then select the subnets that can be used to launch instances.

__NOTE__: By default only one subnet will be available from this guide.  If you want to deploy into multiple availability zones you will need to:

* Create more subnets within your VPC
* Associate all of these subnets to the VPCs public route table

For a guide on adding subnets please refer to [Amazons documentation](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/VPC_Subnets.html#AddaSubnet).

#### 4.2.10 Permissions

You don't need to make any changes here.

#### 4.2.11 Review

Finally, select "Launch" to launch the application.

<a name="beanstalk-rds" />

### 4.3 Configure Elastic Beanstalk with the RDS details

**In the Beanstalk UI sidebar for your environment, wait until you see a Red status of "Degraded" before proceeding. Don't worry about "Degraded" - it simply means that the Iglu Server can't start because it cannot access the RDS database yet.**

Now select "Configuration" and edit the "Software Configuration" settings.

Under "Environment Properties", add the following environment properties:

* `IGLU_PORT`: set this to 5000 for Beanstalk
* `IGLU_PG_DBNAME`: the name of your RDS database
* `IGLU_PG_USERNAME`: the username for your RDS database
* `IGLU_PG_PASSWORD`: the password for your RDS database
* `IGLU_PG_HOSTNAME`: the endpoint for your RDS database, without the `:port` on the end
* `IGLU_PG_PORT`: the port for your RDS database, probably 5432

__Wait__ for the deployment to finish before continuing.

[Back to top](#top)

<a name="final-setup" />

## 5. RDS setup part 2

<a name="rds-superuser-key" />

### 5.1 Upload a superuser API key to the database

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

**Please note that the `uid` will be inserted into the database in lower-case.**

You can now disconnect.

[Back to top](#top)

<a name="tighten-rds-perms" />

### 5.2 Tighten RDS security permissions

Now let's update the security group for your RDS database instance to only allow access from the Elastic Beanstalk cluster:

* In the Beanstalk UI for your app, click on "Configuration", then "Instances", and note down the entry under "EC2 security groups"
* In the RDS UI for your instance, click on "See details", click on the entry listed against "Security Groups", then click on the "Inbound" tab and change the Source from "0.0.0.0/0" to the id of the EC2 security group.

You can also choose to whitelist the subnets that the application will be launched.

* In the VPC UI write down the CIDR ranges (eg "192.168.0.1/24") of all the subnets that you are currently using with the Elasticbeanstalk deployment.
* In the RDS UI for your instance, click on "See details", click on the entry listed against "Security Groups", then click on the "Inbound" tab and change the Source from "0.0.0.0/0" to the CIDR range you wrote down.  Add new entries for all the CIDR addresses.

[Back to top](#top)

<a name="testing" />

## 6. Testing

<a name="test-get" />

### 6.1 Getting a schema

The Iglu Server initially contains just one JSON Schema, which you can fetch like so:

```
$ curl -X GET "${beanstalk_uri}/api/schemas/com.snowplowanalytics.self-desc/schema/jsonschema/1-0-0"
{
  "$schema" : "http://json-schema.org/draft-04/schema#",
  "description" : "Meta-schema for self-describing JSON schema",
  "self" : {
    "vendor" : "com.snowplowanalytics.self-desc",
    "name" : "schema",
    "format" : "jsonschema",
    "version" : "1-0-0"
  },
  ...
```

[Back to top](#top)

<a name="test-put" />

### 6.2 Adding a public schema

First we need to create a user who can create schemas for this vendor prefix:

```
$ curl -X POST "${beanstalk_uri}/api/auth/keygen?vendor_prefix=com.example_company" -H "apikey: ${apikey}"
{
  "read" : "223812b2-4c12-4d92-ac31-0b9f84628f1a",
  "write" : "202ea1eb-7b12-4e0e-ae99-2a0d672feb1b"
}
$ wget https://raw.githubusercontent.com/snowplow/example-event-dictionary/master/schemas/com.example_company/example_event/jsonschema/1-0-0
$ curl -X POST -d @1-0-0 "${beanstalk_uri}/api/schemas/com.example_company/example_event/jsonschema/1-0-0?isPublic=true" -H "apikey: 202ea1eb-7b12-4e0e-ae99-2a0d672feb1b"
{
  "status" : 201,
  "message" : "Schema successfully added",
  "location" : "/api/schemas/com.example_company/example_event/jsonschema/1-0-0"
}
```

[Back to top](#top)

<a name="test-list" />

### 6.3 Listing all public schemas

The Iglu Server now contains two public JSON Schemas:

```
$ curl -X GET "${beanstalk_uri}/api/schemas/public"
[ {
  "$schema" : "http://json-schema.org/draft-04/schema#",
  "description" : "Meta-schema for self-describing JSON schema",
...
, {
  "$schema" : "http://iglucentral.com/schemas/com.snowplowanalytics.self-desc/schema/jsonschema/1-0-0#",
  "description" : "Schema for an example event",
...
} ]
```

[Back to top](#top)
