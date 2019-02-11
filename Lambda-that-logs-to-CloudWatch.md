# Lambda function that logs message to CloudWatch

## I have created a lambda function that logs to CloudWatch.
as you can see if you go to:

https://mtgvv605f5.execute-api.us-west-2.amazonaws.com/default/Nork_lambda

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



