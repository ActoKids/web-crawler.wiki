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
OFA = "https://outdoorsforall.org/events-news/calendar/"
```
# How it works
Runs a array of URL's to crawl and scrape potential events and is used in conjunction with beautifulsoup, urllib, and selenium to parse the html on the page. Once soup has been made it will look for additional links to crawl to for scraping. Each page is scanned looking for a Title, Description, Location, Price, and Date. Other links that are not relevant are ignored once it is determined so.
### Non JavaScript based website - (Such as Eventbrite)
URLLIB is used to access and return the webpage link. We access and gather the soup data to scrape the page.

### JavaScript based website (Such as Outdoors for All)
Selenium is used to access the webpage and click the javascript links to get to the event pages.

# Running the crawler
Make sure beautiful soup is installed before running.
Once done just simply navigate to scripts/browserCrawler and select browserCrawler.py or crawler.py to run all crawlers.
A terminal should open and you will see printed messages indicating the queue, the link that is being stored, and if its being ignored.

# Example of output
Following is the JSON generated -
```
{
    "Disabilities Rock!": {
        "Title": "Disabilities Rock!",
        "Date": "Wed, February 6, 2019",
        "Location": " Expedia Group 645 Elliott Avenue West  #200  Seattle, WA 98119  ",
        "Description": "None",
        "Price": "Free"
    },
    "Disability is an Asset: An Evening with Haben Girma": {
        "Title": "Disability is an Asset: An Evening with Haben Girma",
        "Date": "Wed, February 13, 2019",
        "Location": " The Lyceum @ The Husky Union Building 4001 East Stevens Way Northeast  The Lyceum  Seattle, WA 98195  ",
        "Description": "None",
        "Price": "Free"
    },
    "A Wake For The Seattle Viaduct": {
        "Title": "A Wake For The Seattle Viaduct",
        "Date": "Wed, January 23, 2019",
        "Location": " Cafe Nordo (The Knife Room) 103 S Main St  Seattle, WA 98104  ",
        "Description": "In early January, the Seattle viaduct will close for the last time. In February, the wrecking ball 
                        will turn this beloved (or hated) structure to dust. Perhaps you drove on it every day to get back 
                        and forth from work. Perhaps you ran on it during the Rock n\u2019 Roll Marathon, or used it every 
                        time you went to a Mariners game.",
        "Price": "Free"
    },
    ...
}
```
```
{
    "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1428&calendar_id=333899&more_info=N&export_date=Jan%2027,%202019&category=8": {
        "URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1422&calendar_id=333899&more_info=N&export_date=Mar%2002,%202019&category=8",
        "Title": "Steven's Saturdays",
        "Time": "9-11am 9am-2pm 12-2pm ",
        "Location": "Steven's Pass\n\n\n\n\n\n\n\n\n\n\n",
        "Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February. Lessons DO NOT meet on January 19th, February 2nd, or February 16th.9-11am9am-2pm12-2pm",
        "Date": "2019-03-02 00:00:00"
    },
    "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1429&calendar_id=333899&more_info=N&export_date=Jan%2027,%202019&category=8": {
        "URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1422&calendar_id=333899&more_info=N&export_date=Mar%2002,%202019&category=8",
        "Title": "Steven's Saturdays",
        "Time": "9-11am 9am-2pm 12-2pm ",
        "Location": "Steven's Pass\n\n\n\n\n\n\n\n\n\n\n",
        "Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February. Lessons DO NOT meet on January 19th, February 2nd, or February 16th.9-11am9am-2pm12-2pm",
        "Date": "2019-03-02 00:00:00"
    },
    "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1430&calendar_id=333899&more_info=N&export_date=Jan%2030,%202019&category=8": {
        "URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1422&calendar_id=333899&more_info=N&export_date=Mar%2002,%202019&category=8",
        "Title": "Steven's Saturdays",
        "Time": "9-11am 9am-2pm 12-2pm ",
        "Location": "Steven's Pass\n\n\n\n\n\n\n\n\n\n\n",
        "Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February. Lessons DO NOT meet on January 19th, February 2nd, or February 16th.9-11am9am-2pm12-2pm",
        "Date": "2019-03-02 00:00:00"
    },
...
}
```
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
[Dynamo Table](https://i.ibb.co/N7GWzGC/dynamo.png)