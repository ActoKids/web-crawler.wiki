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

* Dashboard is ready for both EC2 and Google Calendar
[![](http://i65.tinypic.com/281bmlg.png)](http://i65.tinypic.com/281bmlg.png)

## How to add log events to Logging-
* Click on Logs -> Actions -> Create log group -> Enter log name "crawlerlogs" -> Create log group
[![](http://i63.tinypic.com/1g6y1.jpg)](http://i63.tinypic.com/1g6y1.jpg)

* Click on crawlerlogs -> Create Log Stream -> Enter name of log stream -> Create Log Stream
[![](http://i68.tinypic.com/2m60hg3.jpg)](http://i68.tinypic.com/2m60hg3.jpg)

## Example Log Display
[![](http://i64.tinypic.com/1zy9geq.jpg)](http://i64.tinypic.com/1zy9geq.jpg)