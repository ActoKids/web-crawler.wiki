The Google Calendar Crawler scrapes an individual Google Calendar to pull limited event information.

### Dependencies -
Python - https://www.python.org/downloads/   
Pip - https://pip.pypa.io/en/stable/installing/   
Google API - through a pip install

### What it does - 
The crawler uses a Google Play Developer token and OAuth to gain access to individual Google Calendars. From there, the crawler scrapes the event title, date, start time and end time.

### How to run -
Install Python and Pip. From there, you will run the following command:

`$ pip install --upgrade google-api-python-client google-auth-httplib2 google-auth-oauthlib`

Copy their code with your token and the program will return the 10 closest upcoming events on that calendar. This program converts that data into JSON format.