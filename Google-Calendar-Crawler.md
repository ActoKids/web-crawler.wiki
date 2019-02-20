The Google Calendar Crawler scrapes an individual Google Calendar to pull limited event information.

### Dependencies
Python - https://www.python.org/downloads/   
Pip - https://pip.pypa.io/en/stable/installing/   
Google API - through a pip install below

### How it works
The crawler uses a gmail token and OAuth to gain access to individual Google Calendars. From there, the crawler scrapes the event for details.

### How to run
Install Python and Pip. From there, you will run the following command:

`$ pip install --upgrade google-api-python-client google-auth-httplib2 google-auth-oauthlib`

The first time you run the program it will ask you to choose a calendar. From there, you may choose which one of your calendars to crawl with the program based on the email associated with that calendar. Make sure the folder holds the credentials.json and token.pickle files. Information for these can be found in the Secrets Manager.

### Visual example
![](https://media.giphy.com/media/4JU3lx31w6NCSmLsqF/source.gif)

### Example output
```    
{  
   "NWBA National Championships - Juniors":{  
      "Status":"confirmed",
      "URL":"https://www.google.com/calendar/event?eid=NDI3NXB0YmEyczBuMjNvb21zazZyZjBjZzUgZWpvaG5zb245ODM5NkBt",
      "End Time":null,
      "Description":"The Seattle Jr Sonics - Varsity team will be in Chicago for Nationals. Congratulations team on your hard work this season to qualify as a Top 16 team. #GoSonics\n\n\nDrop by for some games \n\nTBA",
      "Title":"NWBA National Championships - Juniors",
      "Date":"2019-03-29",
      "Location":"null",
      "Email":"ejohnson98396@gmail.com",
      "Start Time":null
   },
   "Sled Hockey Practice":{  
      "Status":"confirmed",
      "URL":"https://www.google.com/calendar/event?eid=aHVpcjYyM3Jnc3JqMzRjcWtoY2NlMjAxdmdfMjAxOTAzMzFUMTk0NTAwWiBlam9obnNvbjk4Mzk2QG0",
      "End Time":"2019-03-31T14:45:00-07:00",
      "Description":"\nSled Hockey practice for all ages with Seattle Adaptive Sports.\nJoin a team practice....bring your water bottle and enthusiasm for hockey.\n\n\n* Development Ice Time for Skills and Practice session (ALL) 12:45am - 1:45pm\n* Advance Competition Practice (invite) 12:45pm - 1:45pm (locker room pre-ice 12:15pm)\n\nSno-King Arena - Renton\n12620 164th Ave SE\nRenton, WA 98059\nArrive 30 minutes early to get ready to get on the ice timely.\n\nTRY IT FREE - Join us and try sled hockey for FREE over 4 consecutive practice dates. Then decide if this is a sport for you.\n\nAll participants must have the ability to follow a sequence of instruction and have adequate upper body control. Some equipment is available for loaning.",
      "Title":"Sled Hockey Practice",
      "Date":null,
      "Location":"Sno-King Ice - Renton, 12620 164th Ave SE, Renton, WA 98059, USA",
      "Email":"ejohnson98396@gmail.com",
      "Start Time":"2019-03-31T12:45:00-07:00"
   },
   "NWBA National Championships - Women":{  
      "Status":"confirmed",
      "URL":"https://www.google.com/calendar/event?eid=NGplOHUzaWxidWliZmlndTdha3FqdHNucjYgZWpvaG5zb245ODM5NkBt",
      "End Time":null,
      "Description":"The Seattle Storm wheelchair basketball team team will be in Chicago for Nationals. Congratulations team on your hard work this season to qualify as a Top 10 team. #GoSonics\n\nDrop by for some games\nTBA",
      "Title":"NWBA National Championships - Women",
      "Date":"2019-03-29",
      "Location":"null",
      "Email":"ejohnson98396@gmail.com",
      "Start Time":null
   },
   "NWBA National Championships - Division III":{  
      "Status":"confirmed",
      "URL":"https://www.google.com/calendar/event?eid=M3ZrOWwxbzZhcXZvOGlua2JibzdvNWJya2UgZWpvaG5zb245ODM5NkBt",
      "End Time":null,
      "Description":"The Seattle Sonics Division III team will be in Chicago for Nationals. Congratulations team on your hard work this season to qualify as a Top 16 team. #GoSonics\n\nDrop by for some games\nGYM\nBroadway Amory Pack\n5917 N Boardway\nChicago, Il 60660",
      "Title":"NWBA National Championships - Division III",
      "Date":"2019-04-05",
      "Location":"5917 N Boardway, Chicago, Il 60660 ",
      "Email":"ejohnson98396@gmail.com",
      "Start Time":null
   },
   "Tuesday Night Basketball":{  
      "Status":"confirmed",
      "URL":"https://www.google.com/calendar/event?eid=MTA3bTB0aHZhcTlpNnFkazBpcDBzdG9xY3ZfMjAxOTAzMjdUMDEwMDAwWiBlam9obnNvbjk4Mzk2QG0",
      "End Time":"2019-03-26T20:00:00-07:00",
      "Description":"\nGreat pick-up game of wheelchair basketball\n\nWashington Middle School\n2101 S Jackson St \n\nSeattle 98144 \n\nCost: FREE\n\nQuestions?? email info@seattleadaptivesports.org or call 206.963.0916",
      "Title":"Tuesday Night Basketball",
      "Date":null,
      "Location":"Washington Middle School, 2101 S Jackson St, Seattle, WA 98144, USA",
      "Email":"ejohnson98396@gmail.com",
      "Start Time":"2019-03-26T18:00:00-07:00"
   },
   "Wheelchair Basketball Practice":{  
      "Status":"confirmed",
      "URL":"https://www.google.com/calendar/event?eid=M2V1b2JtdDE4bG9oazVzNnAyajRncjU4b2tfMjAxOTA0MDZUMTgwMDAwWiBlam9obnNvbjk4Mzk2QG0",
      "End Time":"2019-04-06T15:00:00-07:00",
      "Description":"Wheelchair basketball practice for all ages with Seattle Adaptive Sports.\nJoin a team practice....bring your water bottle and enthusiasm for basketball.\nPrep 11am - 1pm\nVarsity 11am \u2013 2pm\nAdults Noon - 3pm\n\nEckstein Middle School\n\n3003 NE 75th St\nSeattle, WA 98115\n(north of the UW in Ravenna area)\nAll participants must have the ability to follow a sequence of instruction and have adequate upper body control. Some equipment is available for loaning.",
      "Title":"Wheelchair Basketball Practice",
      "Date":null,
      "Location":"Eckstein Middle School, 3003 NE 75th St, Seattle, WA 98115, USA",
      "Email":"ejohnson98396@gmail.com",
      "Start Time":"2019-04-06T11:00:00-07:00"
   },
   "Seattle Adaptive Tennis":{  
      "Status":"confirmed",
      "URL":"https://www.google.com/calendar/event?eid=Nmk0YzVhcnZlMmM4cHVpaWw0cmxkdDZkbWtfMjAxOTA1MTdUMDEwMDAwWiBlam9obnNvbjk4Mzk2QG0",
      "End Time":"2019-05-16T19:30:00-07:00",
      "Description":"\nSit or Standing, come join us for adaptive tennis skill building sessions. Open for youth & adults, beginner to advance. \n\nLearn from Anthony Anderson, top ranked doubles sit tennis player in the USA and\nDan James, retired Team USA wheelchair tennis coach of 20 yrs. \n\n\nBring your water bottle and enthusiasm for tennis!!\nLimited equipment available to loan: tennis rackets and sports wheelchairs\n\nAll participants must have the ability to follow a sequence of instruction and have adequate upper body control.",
      "Title":"Seattle Adaptive Tennis",
      "Date":null,
      "Location":"Tennis Center at Sand Point, 7135 Sportsfield Dr NE, Seattle, WA 98115, USA",
      "Email":"ejohnson98396@gmail.com",
      "Start Time":"2019-05-16T18:00:00-07:00"
   }
}
```