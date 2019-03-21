The Google Calendar Crawler scrapes an individual Google Calendar to pull event information.

### Dependencies
Access to AWS Lambda and DynamoDB

### How it works
The crawler uses a gmail token and OAuth to gain access to individual Google Calendars. From there, the crawler scrapes the calendar for event details. The calendar being scraped depends on the email associated with it. In order to change the calendar, first add it to the gmail account you want to use as your base. From there, you can change the calendar you'd like to scrape by changing the email on line 50 in the lambda_function.py file:
`events_result=service.events().list(calendarId="whateverEmailYouWant"...`

### How to run
Make sure you have access to AWS Lambda. 

Go to [our GitHub Google lambda](https://github.com/ActoKids/web-crawler/tree/dev/scripts/lambda/google) and save that zip folder locally. If you delete the token.pickle file, the first time you run the program it will ask you to choose a gmail account. The lambda function has an email account already in place on line 50. Simply change that email to the one associated with the calendar you want to scrape and the program will scrape that calendar data and write it to DynamoDB. Once you have successfully ran the program outside of Lambda, you can move forward.

Open AWS Lambda, create a new function. When you open that function, go down to 'Function code' and for 'Code entry type' select 'Upload a .zip file'. Upload the zip file and create a new Test event at the top of the page (you can name this whatever you want). When you hit 'Test', the function will run and write to DynamoDB.

### Visual example
![](https://media.giphy.com/media/EEzugR0dmLbQQ3wtOS/source.gif)

### Example output
```    
"event_id": str(uuid.uuid5(uuid.NAMESPACE_DNS, event['summary'] + event['start'].get('date'))), 
                                        "event_name": event['summary'], 
                                        'description': event['description'], 
                                        'contact_email': "info@seattleadaptivesports.org", 
                                        'event_status': event['status'], 
                                        'location_address': event['location'], 
                                        'event_link': event['htmlLink'], 
                                        'start_date_time': event['start'].get('date'), 
                                        'end_date_time': 'Contact Organizer for Details', 
                                        'activity_type': 'Contact Organizer for Details', 
                                        'org_name': 'Seattle Adaptive Sports', 
                                        'frequency': 'Once', 
                                        'cost': 'Contact Organizer for Details',
                                        'min_age': '?', 
                                        'max_age': '?', 
                                        'disability_types': 'Contact Organizer for Details', 
                                        'inclusive_event': 'Contact Organizer for Details', 
                                        'approver': 'Contact Organizer for Details', 
                                        'created_timestamp': str(datetime.now()), 
                                        'contact_name': 'Organization Admin', 
                                        'contact_phone': '(206)963-0916', 
                                        'location_name': 'Contact Organizer for Details', 
                                        'picture_url': 'https://pbs.twimg.com/profile_images/494134906/Seattle_Adaptive_Sports_Logo_400x400.gif', 
                                        'user_name': 'Admin'},
                                        ConditionExpression = "attribute_not_exists(event_id)"
```