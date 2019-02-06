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
A terminal should open and you will see printed messages indicating the queue, when it finishes the scrape, and if there is any error with a link.
![](https://media.giphy.com/media/THldabLHpKDbZbXpcl/source.gif)
![](https://media.giphy.com/media/3JTVPzxaIxfK0DxYfT/source.gif)
![](https://media.giphy.com/media/cdCXVKB4sgrN2WfJMC/source.gif)
# Example of output
Following is the JSON generated -   
EventBrite
```
{
    "https://www.eventbrite.com/e/disability-is-an-asset-an-evening-with-haben-girma-registration-54882695620?aff=ebdssbdestsearch": {
        "URL": "https://www.eventbrite.com/e/disability-is-an-asset-an-evening-with-haben-girma-registration-54882695620?aff=ebdssbdestsearch",
        "Location": "North Ballroom Husky Union Building North Ballroom Husky Union Building 4001 East Stevens Way Northeast  North Ballroom Husky Union Building North Ballroom Husky Union Building 4001 East Stevens Way Northeast  North Ballroom  ",
        "Title": "Disability is an Asset: An Evening with Haben Girma",
        "Date": "2019-02-13",
        "Time": "\n\t\t\t\t\t\t\tWed, February 13, 2019, 5:00 PM \u2013 7:00 PM PST\n\t\t\t\t\t\t",
        "Description": "VENUE CHANGE: This event has moved to a larger venue the North Ballroom in the Husky Union Building (HUB). Now taking additional RSVP's.  VENUE CHANGE: This event has moved to a larger venue the North Ballroom in the Husky Union Building (HUB). Now taking additional RSVP's.  Image: A close-up of Haben Girma. She is smiling and wearing a black textured dress with a blue background behind her.  "
    },
    "https://www.eventbrite.com/e/p4p-presents-models-of-disability-how-do-we-ensure-everyone-belongs-tickets-55034038290?aff=ebdssbdestsearch": {
        "URL": "https://www.eventbrite.com/e/p4p-presents-models-of-disability-how-do-we-ensure-everyone-belongs-tickets-55034038290?aff=ebdssbdestsearch",
        "Location": "Beaver Lake Lodge Beaver Lake Lodge Beaver Lake Lodge  Beaver Lake Lodge Beaver Lake Lodge Beaver Lake Lodge  25201 SE 24th St  ",
        "Title": "P4P Presents: 'Models of Disability - How do we ensure everyone belongs?':",
        "Date": "2019-04-30",
        "Time": "\n\t\t\t\t\t\t\tTue, April 30, 2019, 7:00 PM \u2013 8:30 PM PDT\n\t\t\t\t\t\t",
        "Description": "P4P Presents: 2019 Community Conversations Series: 'Models of Disability - How do we ensure everyone belongs?': P4P Presents: 2019 Community Conversations Series: 'Models of Disability - How do we ensure everyone belongs?': Are you wondering how to be a meaningful ally to disabled people, the largest minority in the US? Are you familiar with the medical and social models of disability, how they've influenced societal structures, and shape our thinking around disability and equity today? What is Disability Pride? Come join a conversation around these and other questions as we learn together how to begin to make sure that everyone belongs.\t "
    },
    "https://www.eventbrite.com/e/2019-transition-workshop-healthy-relationships-developmental-disabilities-tickets-53019118611?aff=ebdssbdestsearch": {
        "URL": "https://www.eventbrite.com/e/2019-transition-workshop-healthy-relationships-developmental-disabilities-tickets-53019118611?aff=ebdssbdestsearch",
        "Location": "Skagit Valley College- Angst Hall Room A135 Skagit Valley College- Angst Hall Room A135 2405 E. College Way  Skagit Valley College- Angst Hall Room A135 Skagit Valley College- Angst Hall Room A135 2405 E. College Way  Mount Vernon, WA 98273  ",
        "Title": "2019 Transition Workshop: Healthy Relationships & Developmental Disabilitie...",
        "Date": "2019-02-07",
        "Time": "\n\t\t\t\t\t\t\tThu, February 7, 2019, 6:00 PM \u2013 7:30 PM PST\n\t\t\t\t\t\t"
    },
    ...
}
```   
Outdoors for All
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