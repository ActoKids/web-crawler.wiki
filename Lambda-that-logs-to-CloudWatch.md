# Lambda function that logs message to CloudWatch

## I have created a lambda function that logs to CloudWatch.
as you can see if you go to:

https://mtgvv605f5.execute-api.us-west-2.amazonaws.com/default/Nork_lambda

Here is the function created in the AWS lambda panel:
[![](http://kyrrahnork.com/GitImages/lambdaFunction.PNG)](http://kyrrahnork.com/GitImages/lambdaFunction.PNG)

and here is the code:

```java
exports.handler = async (event) => {
    // TODO implement
    console.log('Logging Nork_Lambda!');
    const response = {
        statusCode: 200,
        body: JSON.stringify('Hello from Nork_Lambda!'),
    };
    return response;
};
```

the function logs a message that is recorded in CloudWatch as shown here:
[![](http://kyrrahnork.com/GitImages/CWLog2.PNG)](http://kyrrahnork.com/GitImages/CWLog2.PNG)
as you can see, CloudWatch has logged all of the times I have run the function.



