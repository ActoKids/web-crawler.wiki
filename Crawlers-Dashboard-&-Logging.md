This dashboard and logging will monitor the lambda functions and to make sure that they work as expected without burning through resources.

## Lambda function to add to dashboard and logging-
*  ad440-w19-lambda-crawler-launchec2
* ad440-w19-lambda-crawler-googlecrawler

## How to add to function's metrics to dashboard-
Opens the website [https://outdoorsforall.org/events-news/calendar/](https://outdoorsforall.org/events-news/calendar/) and parses three months of events from the current month. Produce a list of events' data and outout json file. Displays timestamp of start time and end time, logs connecting to link successful or failed, links of events found.

# Running the crawler
Make sure ALL dependencies are installed before running AND that you have ran OFASraper.py first.
Once done simply run the OFAScraper.py script and wait until it finishes creating the json.

![Screen1](http://tinyurl.com/y5x8pdqk)
![Screen2](https://imgur.com/a/Qrs6m0k)

# Example of output
Following is the JSON generated -   
# Crawlers Dashboard and Logging

## I have created a lambda function that logs to CloudWatch.


Here is the function created in the AWS lambda panel:
[![](http://kyrrahnork.com/GitImages/lambdaFunction.PNG)](http://kyrrahnork.com/GitImages/lambdaFunction.PNG)

and here is the code:

```python
import json
import logging
logger = logging.getLogger()
logger.setLevel(logging.INFO)

def lambda_handler(event, context):
    logging.info('Nork Lambda Test')
    return {
        'statusCode': 200,
        'body': json.dumps('Hello from Lambda!')
    }
```

the function logs a message that is recorded in CloudWatch as shown here:
[![](http://kyrrahnork.com/GitImages/CWLog2.PNG)](http://kyrrahnork.com/GitImages/CWLog2.PNG)
as you can see, CloudWatch has logged all of the times I have run the function.



