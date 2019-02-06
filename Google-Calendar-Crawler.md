The Google Calendar Crawler scrapes an individual Google Calendar to pull limited event information.

### Dependencies
Python - https://www.python.org/downloads/   
Pip - https://pip.pypa.io/en/stable/installing/   
Google API - through a pip install below

### How it works
The crawler uses a Google Play Developer token and OAuth to gain access to individual Google Calendars. From there, the crawler scrapes the event title, date, start time and end time.

### How to run
Install Python and Pip. From there, you will run the following command:

`$ pip install --upgrade google-api-python-client google-auth-httplib2 google-auth-oauthlib`

Copy their code with your token and the program will return the 10 closest upcoming events on that calendar. This program converts that data into JSON format.

### Example output
```    
{
    "NWBA National Championship - Division 1": {
        "Date": "2019-03-22",
        "Description": "\nThe Seattle Sonics Division 1 team will be in Cleveland, OH for Nationals. Congratulations team 
                        on your hard work this season to qualify as a Top 16 team. #Go Sonics\n\nDrop by for some games 
                        \n\nGYM\nTallmadge Recreaction\n46 N Munroe Rd\nTellmadge, OH",
        "Email": "ad440crawler@gmail.com",
        "Location": "46 N Munroe Rd, Tellmadge, OH ",
        "Time": null,
        "Title": "NWBA National Championship - Division 1"
    },
    "NWBA National Championships - Division III": {
        "Date": "2019-04-05",
        "Description": "The Seattle Sonics Division III team will be in Chicago for Nationals. Congratulations team on 
                        your hard work this season to qualify as a Top 16 team. #GoSonics\n\nDrop by for some 
                        games\nGYM\nBroadway Amory Pack\n5917 N Boardway\nChicago, Il 60660",
        "Email": "ad440crawler@gmail.com",
        "Location": "5917 N Boardway, Chicago, Il 60660 ",
        "Time": null,
        "Title": "NWBA National Championships - Division III"
    },
    "Omaha Basketball Tournament": {
        "Date": "2019-02-09",
        "Description": "\nIn Omaha, Nebraska?!! Drop by to see the Seattle Jr Sonics Varsity team at the Mid-West 
                        Conference Regional wheelchair basketball tournament. #GoSonics!\n\n\nGymUniversity of Nebraska- 
                        Omaha\nUNO Fieldhouse\n6323 Maverick Plaza\nOmaha, NE 68132",
        "Email": "ad440crawler@gmail.com",
        "Location": "6323 Maverick Plaza, Omaha, NE 68132",
        "Time": null,
        "Title": "Omaha Basketball Tournament"
    }
}
```