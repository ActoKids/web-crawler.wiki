# AWS - EC2
Welcome, this page is dedicated to informing on how to use the EC2 instance to scrape Outdoor's for All and Shadow Seals.   
**Outdoor's for All** -   
https://outdoorsforall.org/events-news/calendar/   
**Shadow Seals** -   
http://www.shadowsealsswimming.org/Calendar.html

# How it works
The ec2 instance is hosted on the AWS cloud. It is triggered by lambda which then turns on the instance and runs the scrapers. The scrapers then will write to Dynamo as well as produce log files, **ofalog.log and sslog.log**. These log files are then uploaded to Cloudwatch by the Cloudwatch Agent and then shows the logs. We are still discussing the triggers for this lambda but currently it is triggered every 24 hours.

# Lambda Function
The following is the code for the Lambda Function. On trigger the lambda will open a ec2 client and start the ec2 instance by ID. Followed by a confirmation message on the instance('s) that were launched.
```
import boto3
region = 'us-east-1'
instances = ['i-0a9c5fe477ab2c1cb']

def lambda_handler(event, context):
    ec2 = boto3.client('ec2', region_name=region)
    ec2.start_instances(InstanceIds=instances)
    print('started your instances: ' + str(instances))
```
![](http://tinypic.com/view.php?pic=23sywwx&s=9)
OFAScraper and SSScraper on AWS