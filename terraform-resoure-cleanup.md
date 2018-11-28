Terraform for ELBs and AMIs listing and Decommissioning


Abstract:

The idea behind this project is to have an centralised solution which can access to multi account for resource optimization and once resource analysis done it should share an list of such resources with which we can initiate a resource clean-up process.


Requirement:

Terraform for driving total process on aws accounts
Python script for performing analysis
Small shell script to get ELB details which is not easily available


Design Details:




So from above architecture we have divided the work modules in three different parts
Information gathering
Information Analysis
Resource list for cleanup



Implementation Details:

In this project we are focused on AMI(Amazon Machine Image) & ELB(Elastic Load Balancer) and in order to processed with detailed analysis we first have to gather all information related to these resources.So the process is as listed below.

AMI:
For AMI we have to collect it’s related information which may be dependant on AMI for it’s working,like AutoScaling groups which uses Launch Configuration templates for management of underlying infrastructure module which consist of EC2 instance(for these instances LaunchConfiguration uses AMI’s which we can not delete).secondly we need to gather instance details to make sure we are not including AMI’s in cleanup process which are used to launch these instances.


Script Implementation Details:

Terraform is the base script which will drive every other segment starting from information gathering till reports generation so the code flow goes like this:


resource "null_resource" "image-list"{
   provisioner "local-exec" {
        command = "aws ec2 describe-images --owners 846676044142 --image-ids ami-3c392d47 --query 'Images[*].{ID:ImageId,N:Name,Date:CreationDate,snapID:BlockDeviceMappings[0].Ebs.SnapshotId}' --output text >> image-list.csv"
 
        }
}

Here we are using terraform’s null_resource type to fetch aws resource details which we will be storing in a csv file as shown in above code block.
Likewise we will be gathering all details for ASG,LCF,AMI & Instance

Analysis of AMI Implementation:

import pandas as pd
 
# Create Dataframes of all CSV's
df1 = pd.read_csv('lcf-details.csv')
df2 = pd.read_csv('image-details.csv')
df3 = pd.read_csv('instance-details.csv')
 
 
# Fetch Dependant AMI details and store in separate csv files
merge1 = df1.merge(df2,on='AMI_ID')
 
print(merge1)
 
merge2 = merge1.merge(df3,on='AMI_ID')
merge2.to_csv('Dependant_AMI_LIST.csv')
 
# Feetch a final list and also contain Dependant data on top for our reference
result1=df1.merge(df2,on='AMI_ID',how='right')
result2=result1.merge(df3,on='AMI_ID',how='left')
result2.to_csv('Final_AMI_LIST.csv')


We are taking Pandas library advantage for performing merge operation which somehow works similar to VLookup of excel. So in above code we will be creating a dataframe object of all csv files on which we have to perform the analysis and then we will be performing merge operation on it. So here we will be using Left join so that we can remove redundant data.


Cleanup of redundant AMI:

Once we have analysis result then we can go ahead for resource clean-up. THis has to be an manual work as there may be situation where some listed resource may be important for some engineer or team so we will prepare a manual final list of AMI’s and we can loop around that list and do the cleanup as below


connection = boto.ec2.connect_to_region('us-east-1', \ aws_access_key_id='yourkey', \ aws_secret_access_key='yoursecret', \ proxy=yourProxy, \ proxy_port=yourProxyPort)
images = connection.get_all_images(image_ids=['ami-cf86xxxx']) images[0].deregister()



Little info on joins:
Different Types of SQL JOINs
Here are the different types of the JOINs in SQL:
(INNER) JOIN: Returns records that have matching values in both tables
LEFT (OUTER) JOIN: Return all records from the left table, and the matched records from the right table
RIGHT (OUTER) JOIN: Return all records from the right table, and the matched records from the left table
FULL (OUTER) JOIN: Return all records when there is a match in either left or right table




PD merge operation works closely to SQL joins so we can understand the working from above diagrams.







ELB :

So for ELB the process is similar as with AMI just a small difference is that we have to use a shell script to get these ELB details along with instance count as there is no direct way to do it from AWS CLI.

ELB Fetch script:


#!/bin/bash
 
for i in `aws elb describe-load-balancers|sed -ne 's/"LoadBalancerName": "\(.*\)",/\1/gp'`; do echo -n "$i "; aws elb describe-load-balancers --load-balancer-name $i|grep -c InstanceId;done >> elb-instance-list.csv

So above script gives us a csv with below details:

ELBNAME
COUNT
XYZ-prod-XXX-1OLO7QDO62N5Q
1
XYZ-prod-XXX-1OWYR8B1WNYMB
1
XYZ-prod-XXX-19AQBPWYRXBJ7
0
XYZ-prod-XXX-UGZDZY2M4BIT
0

Once we have ELB details along with instance count again will go with terraform’s null_resource type to fetch ASG details to perform further analysis.









ELB Analysis with python script:

import pandas as pd
 
# Create Dataframes of all CSV's
df1 = pd.read_csv('elb-instance-list.csv')
df2 = pd.read_csv('elb-asg-list.csv')
 
merge1 = df1.merge(df2,on='ELBNAME')
merge1.to_csv('DEPENDANT-ELB.csv')
 
# Fetch Dependant AMI details and store in seperate files
merge2 = df1.merge(df2,on='ELBNAME',how='left')
merge2.to_csv('ELB-FINAL.csv')



Cleanup of redundant ELB:

Once we have analysis result then we can go ahead for resource clean-up. THis has to be an manual work as there may be situation where some listed resource may be important for some engineer or team so we will prepare a manual final list of ELB’s and we can loop around that list and do the cleanup as below

response = client.delete_load_balancer( LoadBalancerName='string')



