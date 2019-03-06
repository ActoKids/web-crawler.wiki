This dashboard and logging will monitor the lambda functions and to make sure that they work as expected without burning through resources.

## Lambda function to add to dashboard and logging-
*  ad440-w19-lambda-crawler-launchec2
* ad440-w19-lambda-crawler-googlecrawler

## How to add to function's metrics to dashboard-
* Click on AWS CloudWatch -> Dashboard -> Create dashboard
[![](http://i65.tinypic.com/o6mn89.jpg)](http://i65.tinypic.com/o6mn89.jpg)

* Click on Add widget -> Choose Widget type -> Configure
[![](http://i63.tinypic.com/1xn9l.jpg)](http://i63.tinypic.com/1xn9l.jpg)

* Click on All metrics -> Lambda -> By Function Name -> Select all metrics from a function -> Create widget
[![](http://i64.tinypic.com/xduu0x.jpg)](http://i64.tinypic.com/xduu0x.jpg)

Running the crawler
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



