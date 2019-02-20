The Browser Crawler scrapes a specified URL (Or more in the future) to pull the desired information.
# Dependencies -
Python - https://www.python.org/downloads/  
Pip - https://pip.pypa.io/en/stable/installing/  
Beautiful Soup 4 - pip install beautifulsoup4   
Boto3 - pip install boto3   
Selenium - pip install selenium   
dateutil - pip install python-dateutil   
datetime - pip install DateTime   

# Supported URL's
```
EVENT_BRITE = "https://www.eventbrite.com/d/wa--seattle/disability/?page=1"
```
# How it works
Opens the designated URL and grabs all anchor tags found on the page within the main content, also goes through pagination. A json object is created after all URL's are found.

# Running the crawler
Make sure ALL dependencies are installed before running.
Once done simply run the EBCrawler.py script and wait until it finishes creating the json.

![](https://media.giphy.com/media/THldabLHpKDbZbXpcl/source.gif)
![](https://media.giphy.com/media/3JTVPzxaIxfK0DxYfT/source.gif)
![](https://media.giphy.com/media/cdCXVKB4sgrN2WfJMC/source.gif)
# Example of output
Following is the JSON generated -   
EventBrite
```
[
    "https://www.eventbrite.com/e/help-im-invisible-invisible-disabilities-in-the-workplace-tickets-56439603373?aff=ebdssbdestsearch",
    "https://www.eventbrite.com/e/p4p-presents-models-of-disability-how-do-we-ensure-everyone-belongs-tickets-55034038290?aff=ebdssbdestsearch",
    "https://www.eventbrite.com/e/blackafrican-american-community-social-2019-tickets-48468415335?aff=ebdssbdestsearch",
    "https://www.eventbrite.com/e/529-college-savings-plans-for-grandparents-tickets-56454943255?aff=ebdssbdestsearch",
    "https://www.eventbrite.com/e/bridging-family-culture-graduate-school-tickets-55541710752?aff=ebdssbdestsearch",
    ...
]
```
# S3
Once the code finishes writing the JSON file, it will send it to a S3 Bucket
https://s3-us-west-2.amazonaws.com/mjleontest/browser_event_data.json
From there we trigger a Lambda function
# Lambda function
This Lambda function is used to pull data from a S3 bucket and put this data into a dynamoDB
```
import json
import boto3
s3_client = boto3.client('s3')
dynamodb = boto3.resource('dynamodb')
def lambda_handler(event, context):
    bucket = event['Records'][0]['s3']['bucket']['name']
    json_file_name = event['Records'][0]['s3']['object']['key']
    json_object = s3_client.get_object(Bucket=bucket, Key=json_file_name)
    jsonFileReader = json_object['Body'].read()
    jsonDict = json.loads(jsonFileReader)
    table = dynamodb.Table('events')
    print(str(jsonDict))
    for row in jsonDict:
        table.put_item(Item=jsonDict[row])
    return {
        'statusCode': 200,
        'body': json.dumps('Hello from Lambda!')
    }
```
Trigger is currently when the S3 bucket gets updated or receives new data then it will add the content to the DynamoDB
[![Dynamo Table](https://i.ibb.co/N7GWzGC/dynamo.png)](https://i.ibb.co/N7GWzGC/dynamo.png)