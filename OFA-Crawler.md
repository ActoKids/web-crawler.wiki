The OFACrawler opens the calendar from a website [https://outdoorsforall.org/events-news/calendar/](https://outdoorsforall.org/events-news/calendar/) and crawls the events' data from this website for 3 consecutive months from the current month and generates a json file with the results.
# Dependencies -
Python - https://www.python.org/downloads/  
Pip - https://pip.pypa.io/en/stable/installing/  
Beautiful Soup 4 - pip install beautifulsoup4   
dateutil - pip install python-dateutil   
datetime - pip install DateTime   

# How it works
Opens the website [https://outdoorsforall.org/events-news/calendar/](https://outdoorsforall.org/events-news/calendar/) and parses three months of events from the current month. Produce a list of events' data and outout json file. Displays timestamp of start time and end time, logs connecting to link successful or failed, links of events found.

# Running the crawler
Make sure ALL dependencies are installed before running AND that you have ran OFASraper.py first.
Once done simply run the OFAScraper.py script and wait until it finishes creating the json.

![](https://media.giphy.com/media/MuE0EkrRmGh6wGpUiL/source.gif)
![](https://media.giphy.com/media/L12qSZojuelnfuXfIm/source.gif)
# Example of output
Following is the JSON generated -   
EventBrite
```

{
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1428&calendar_id=333899&more_info=N&export_date=Jan%2027,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1428&calendar_id=333899&more_info=N&export_date=Jan%2027,%202019&category=8",
		"Title": "Summit Sundays",
		"Time": "9-11am 9am-2pm 12-2pm ",
		"Location": "The Summit at Snoqualmie",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February.9-11am9am-2pm12-2pm",
		"Date": "2019-01-27 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1429&calendar_id=333899&more_info=N&export_date=Jan%2027,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1429&calendar_id=333899&more_info=N&export_date=Jan%2027,%202019&category=8",
		"Title": "Steven's Sundays",
		"Time": "9-11am 9am-2pm 12-2pm ",
		"Location": "Steven's Pass",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February. Lessons DO NOT meet on January 20th, February 3rd, or February 17th.9-11am9am-2pm12-2pm",
		"Date": "2019-01-27 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1430&calendar_id=333899&more_info=N&export_date=Jan%2030,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1430&calendar_id=333899&more_info=N&export_date=Jan%2030,%202019&category=8",
		"Title": "Downhill Skihawks",
		"Time": "Unknown",
		"Location": "The Summit at Snoqualmie",
		"Description": "The Skihawks are a racing team that is comprised of athletes with intellectual disabilities who train with Outdoors for All and compete in the Special Olympics."
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1419&calendar_id=333899&more_info=N&export_date=Feb%2001,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1419&calendar_id=333899&more_info=N&export_date=Feb%2001,%202019&category=8",
		"Title": "Summit Friday Nights",
		"Time": "4-6pm 4-9pm 7-9pm ",
		"Location": "The Summit at Snoqualmie",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February.4-6pm4-9pm7-9pm",
		"Date": "2019-02-01 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1425&calendar_id=333899&more_info=N&export_date=Feb%2002,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1425&calendar_id=333899&more_info=N&export_date=Feb%2002,%202019&category=8",
		"Title": "Downhill and Cross Country Skihawks",
		"Time": "Unknown",
		"Location": "The Summit at Snoqualmie",
		"Description": "The Skihawks are a racing team that is comprised of athletes with intellectual disabilities who train with Outdoors for All and compete in the Special Olympics.",
		"Date": "2019-02-02 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1336&calendar_id=333899&more_info=N&export_date=Feb%2002,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1336&calendar_id=333899&more_info=N&export_date=Feb%2002,%202019&category=8",
		"Title": "Summit Saturdays",
		"Time": "9-11am 9am-2pm 12-2pm ",
		"Location": "The Summit at Snoqualmie",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February.9-11am9am-2pm12-2pm\u00a0",
		"Date": "2019-02-02 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1421&calendar_id=333899&more_info=N&export_date=Feb%2002,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1421&calendar_id=333899&more_info=N&export_date=Feb%2002,%202019&category=8",
		"Title": "Summit Saturday Nights",
		"Time": "4-6pm 4-9pm 7-9pm ",
		"Location": "The Summit at Snoqualmie",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February.4-6pm4-9pm7-9pm",
		"Date": "2019-02-02 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1360&calendar_id=333899&more_info=N&export_date=Feb%2002,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1360&calendar_id=333899&more_info=N&export_date=Feb%2002,%202019&category=8",
		"Title": "Cross Country Skiing (Nordic)",
		"Time": "Unknown",
		"Location": "Summit at Snoqualmie (Summit EAST)",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowshoe experience. Lessons take place over the course of seven consecutive weekends in January and February."
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1426&calendar_id=333899&more_info=N&export_date=Feb%2002,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1426&calendar_id=333899&more_info=N&export_date=Feb%2002,%202019&category=8",
		"Title": "Snowshoe Saturdays (Nordic)",
		"Time": "Unknown",
		"Location": "Summit at Snoqualmie (Summit EAST)",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowshoe experience. Lessons take place over the course of seven consecutive weekends in January and February."
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1427&calendar_id=333899&more_info=N&export_date=Feb%2002,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1427&calendar_id=333899&more_info=N&export_date=Feb%2002,%202019&category=8",
		"Title": "Touring Saturdays (Nordic)",
		"Time": "Unknown",
		"Location": "Summit at Snoqualmie (Summit EAST)",
		"Description": "This series is open to participants with previous experience snowshoeing or cross country skiing. The Touring program access remote trails, that require an intermediate - advanced level of experience. Participants may go extended periods of time without access to bathrooms, and will be expected to hydrate and eat independently out on the trails. Lessons take place over the course of seven consecutive weekends in January and February."
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1428&calendar_id=333899&more_info=N&export_date=Feb%2003,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1428&calendar_id=333899&more_info=N&export_date=Feb%2003,%202019&category=8",
		"Title": "Summit Sundays",
		"Time": "9-11am 9am-2pm 12-2pm ",
		"Location": "The Summit at Snoqualmie",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February.9-11am9am-2pm12-2pm",
		"Date": "2019-02-03 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1430&calendar_id=333899&more_info=N&export_date=Feb%2006,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1430&calendar_id=333899&more_info=N&export_date=Feb%2006,%202019&category=8",
		"Title": "Downhill Skihawks",
		"Time": "Unknown",
		"Location": "The Summit at Snoqualmie",
		"Description": "The Skihawks are a racing team that is comprised of athletes with intellectual disabilities who train with Outdoors for All and compete in the Special Olympics."
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1419&calendar_id=333899&more_info=N&export_date=Feb%2008,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1419&calendar_id=333899&more_info=N&export_date=Feb%2008,%202019&category=8",
		"Title": "Summit Friday Nights",
		"Time": "4-6pm 4-9pm 7-9pm ",
		"Location": "The Summit at Snoqualmie",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February.4-6pm4-9pm7-9pm",
		"Date": "2019-02-08 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1425&calendar_id=333899&more_info=N&export_date=Feb%2009,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1425&calendar_id=333899&more_info=N&export_date=Feb%2009,%202019&category=8",
		"Title": "Downhill and Cross Country Skihawks",
		"Time": "Unknown",
		"Location": "The Summit at Snoqualmie",
		"Description": "The Skihawks are a racing team that is comprised of athletes with intellectual disabilities who train with Outdoors for All and compete in the Special Olympics.",
		"Date": "2019-02-09 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1336&calendar_id=333899&more_info=N&export_date=Feb%2009,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1336&calendar_id=333899&more_info=N&export_date=Feb%2009,%202019&category=8",
		"Title": "Summit Saturdays",
		"Time": "9-11am 9am-2pm 12-2pm ",
		"Location": "The Summit at Snoqualmie",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February.9-11am9am-2pm12-2pm\u00a0",
		"Date": "2019-02-09 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1421&calendar_id=333899&more_info=N&export_date=Feb%2009,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1421&calendar_id=333899&more_info=N&export_date=Feb%2009,%202019&category=8",
		"Title": "Summit Saturday Nights",
		"Time": "4-6pm 4-9pm 7-9pm ",
		"Location": "The Summit at Snoqualmie",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February.4-6pm4-9pm7-9pm",
		"Date": "2019-02-09 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1422&calendar_id=333899&more_info=N&export_date=Feb%2009,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1422&calendar_id=333899&more_info=N&export_date=Feb%2009,%202019&category=8",
		"Title": "Steven's Saturdays",
		"Time": "9-11am 9am-2pm 12-2pm ",
		"Location": "Steven's Pass",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February. Lessons DO NOT meet on January 19th, February 2nd, or February 16th.9-11am9am-2pm12-2pm",
		"Date": "2019-02-09 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1360&calendar_id=333899&more_info=N&export_date=Feb%2009,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1360&calendar_id=333899&more_info=N&export_date=Feb%2009,%202019&category=8",
		"Title": "Cross Country Skiing (Nordic)",
		"Time": "Unknown",
		"Location": "Summit at Snoqualmie (Summit EAST)",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowshoe experience. Lessons take place over the course of seven consecutive weekends in January and February."
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1426&calendar_id=333899&more_info=N&export_date=Feb%2009,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1426&calendar_id=333899&more_info=N&export_date=Feb%2009,%202019&category=8",
		"Title": "Snowshoe Saturdays (Nordic)",
		"Time": "Unknown",
		"Location": "Summit at Snoqualmie (Summit EAST)",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowshoe experience. Lessons take place over the course of seven consecutive weekends in January and February."
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1427&calendar_id=333899&more_info=N&export_date=Feb%2009,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1427&calendar_id=333899&more_info=N&export_date=Feb%2009,%202019&category=8",
		"Title": "Touring Saturdays (Nordic)",
		"Time": "Unknown",
		"Location": "Summit at Snoqualmie (Summit EAST)",
		"Description": "This series is open to participants with previous experience snowshoeing or cross country skiing. The Touring program access remote trails, that require an intermediate - advanced level of experience. Participants may go extended periods of time without access to bathrooms, and will be expected to hydrate and eat independently out on the trails. Lessons take place over the course of seven consecutive weekends in January and February."
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1428&calendar_id=333899&more_info=N&export_date=Feb%2010,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1428&calendar_id=333899&more_info=N&export_date=Feb%2010,%202019&category=8",
		"Title": "Summit Sundays",
		"Time": "9-11am 9am-2pm 12-2pm ",
		"Location": "The Summit at Snoqualmie",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February.9-11am9am-2pm12-2pm",
		"Date": "2019-02-10 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1429&calendar_id=333899&more_info=N&export_date=Feb%2010,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1429&calendar_id=333899&more_info=N&export_date=Feb%2010,%202019&category=8",
		"Title": "Steven's Sundays",
		"Time": "9-11am 9am-2pm 12-2pm ",
		"Location": "Steven's Pass",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February. Lessons DO NOT meet on January 20th, February 3rd, or February 17th.9-11am9am-2pm12-2pm",
		"Date": "2019-02-10 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1430&calendar_id=333899&more_info=N&export_date=Feb%2013,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1430&calendar_id=333899&more_info=N&export_date=Feb%2013,%202019&category=8",
		"Title": "Downhill Skihawks",
		"Time": "Unknown",
		"Location": "The Summit at Snoqualmie",
		"Description": "The Skihawks are a racing team that is comprised of athletes with intellectual disabilities who train with Outdoors for All and compete in the Special Olympics."
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1419&calendar_id=333899&more_info=N&export_date=Feb%2015,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1419&calendar_id=333899&more_info=N&export_date=Feb%2015,%202019&category=8",
		"Title": "Summit Friday Nights",
		"Time": "4-6pm 4-9pm 7-9pm ",
		"Location": "The Summit at Snoqualmie",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February.4-6pm4-9pm7-9pm",
		"Date": "2019-02-15 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1425&calendar_id=333899&more_info=N&export_date=Feb%2016,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1425&calendar_id=333899&more_info=N&export_date=Feb%2016,%202019&category=8",
		"Title": "Downhill and Cross Country Skihawks",
		"Time": "Unknown",
		"Location": "The Summit at Snoqualmie",
		"Description": "The Skihawks are a racing team that is comprised of athletes with intellectual disabilities who train with Outdoors for All and compete in the Special Olympics.",
		"Date": "2019-02-16 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1336&calendar_id=333899&more_info=N&export_date=Feb%2016,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1336&calendar_id=333899&more_info=N&export_date=Feb%2016,%202019&category=8",
		"Title": "Summit Saturdays",
		"Time": "9-11am 9am-2pm 12-2pm ",
		"Location": "The Summit at Snoqualmie",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February.9-11am9am-2pm12-2pm\u00a0",
		"Date": "2019-02-16 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1421&calendar_id=333899&more_info=N&export_date=Feb%2016,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1421&calendar_id=333899&more_info=N&export_date=Feb%2016,%202019&category=8",
		"Title": "Summit Saturday Nights",
		"Time": "4-6pm 4-9pm 7-9pm ",
		"Location": "The Summit at Snoqualmie",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February.4-6pm4-9pm7-9pm",
		"Date": "2019-02-16 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1360&calendar_id=333899&more_info=N&export_date=Feb%2016,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1360&calendar_id=333899&more_info=N&export_date=Feb%2016,%202019&category=8",
		"Title": "Cross Country Skiing (Nordic)",
		"Time": "Unknown",
		"Location": "Summit at Snoqualmie (Summit EAST)",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowshoe experience. Lessons take place over the course of seven consecutive weekends in January and February."
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1426&calendar_id=333899&more_info=N&export_date=Feb%2016,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1426&calendar_id=333899&more_info=N&export_date=Feb%2016,%202019&category=8",
		"Title": "Snowshoe Saturdays (Nordic)",
		"Time": "Unknown",
		"Location": "Summit at Snoqualmie (Summit EAST)",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowshoe experience. Lessons take place over the course of seven consecutive weekends in January and February."
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1427&calendar_id=333899&more_info=N&export_date=Feb%2016,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1427&calendar_id=333899&more_info=N&export_date=Feb%2016,%202019&category=8",
		"Title": "Touring Saturdays (Nordic)",
		"Time": "Unknown",
		"Location": "Summit at Snoqualmie (Summit EAST)",
		"Description": "This series is open to participants with previous experience snowshoeing or cross country skiing. The Touring program access remote trails, that require an intermediate - advanced level of experience. Participants may go extended periods of time without access to bathrooms, and will be expected to hydrate and eat independently out on the trails. Lessons take place over the course of seven consecutive weekends in January and February."
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1428&calendar_id=333899&more_info=N&export_date=Feb%2017,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1428&calendar_id=333899&more_info=N&export_date=Feb%2017,%202019&category=8",
		"Title": "Summit Sundays",
		"Time": "9-11am 9am-2pm 12-2pm ",
		"Location": "The Summit at Snoqualmie",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February.9-11am9am-2pm12-2pm",
		"Date": "2019-02-17 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1430&calendar_id=333899&more_info=N&export_date=Feb%2020,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1430&calendar_id=333899&more_info=N&export_date=Feb%2020,%202019&category=8",
		"Title": "Downhill Skihawks",
		"Time": "Unknown",
		"Location": "The Summit at Snoqualmie",
		"Description": "The Skihawks are a racing team that is comprised of athletes with intellectual disabilities who train with Outdoors for All and compete in the Special Olympics."
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1422&calendar_id=333899&more_info=N&export_date=Feb%2023,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1422&calendar_id=333899&more_info=N&export_date=Feb%2023,%202019&category=8",
		"Title": "Steven's Saturdays",
		"Time": "9-11am 9am-2pm 12-2pm ",
		"Location": "Steven's Pass",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February. Lessons DO NOT meet on January 19th, February 2nd, or February 16th.9-11am9am-2pm12-2pm",
		"Date": "2019-02-23 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1429&calendar_id=333899&more_info=N&export_date=Feb%2024,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1429&calendar_id=333899&more_info=N&export_date=Feb%2024,%202019&category=8",
		"Title": "Steven's Sundays",
		"Time": "9-11am 9am-2pm 12-2pm ",
		"Location": "Steven's Pass",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February. Lessons DO NOT meet on January 20th, February 3rd, or February 17th.9-11am9am-2pm12-2pm",
		"Date": "2019-02-24 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1422&calendar_id=333899&more_info=N&export_date=Mar%2002,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1422&calendar_id=333899&more_info=N&export_date=Mar%2002,%202019&category=8",
		"Title": "Steven's Saturdays",
		"Time": "9-11am 9am-2pm 12-2pm ",
		"Location": "Steven's Pass",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February. Lessons DO NOT meet on January 19th, February 2nd, or February 16th.9-11am9am-2pm12-2pm",
		"Date": "2019-03-02 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1429&calendar_id=333899&more_info=N&export_date=Mar%2003,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1429&calendar_id=333899&more_info=N&export_date=Mar%2003,%202019&category=8",
		"Title": "Steven's Sundays",
		"Time": "9-11am 9am-2pm 12-2pm ",
		"Location": "Steven's Pass",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February. Lessons DO NOT meet on January 20th, February 3rd, or February 17th.9-11am9am-2pm12-2pm",
		"Date": "2019-03-03 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1422&calendar_id=333899&more_info=N&export_date=Mar%2009,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1422&calendar_id=333899&more_info=N&export_date=Mar%2009,%202019&category=8",
		"Title": "Steven's Saturdays",
		"Time": "9-11am 9am-2pm 12-2pm ",
		"Location": "Steven's Pass",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February. Lessons DO NOT meet on January 19th, February 2nd, or February 16th.9-11am9am-2pm12-2pm",
		"Date": "2019-03-09 00:00:00"
	},
	"https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1429&calendar_id=333899&more_info=N&export_date=Mar%2010,%202019&category=8": {
		"URL": "https://localendar.com/event?DAM=PublishedEvent&m=333899&event_id=1429&calendar_id=333899&more_info=N&export_date=Mar%2010,%202019&category=8",
		"Title": "Steven's Sundays",
		"Time": "9-11am 9am-2pm 12-2pm ",
		"Location": "Steven's Pass",
		"Description": "This series is open to participants of all abilities, with all levels of ski or snowboard experience. Lessons take place over the course of seven consecutive weekends in January and February. Lessons DO NOT meet on January 20th, February 3rd, or February 17th.9-11am9am-2pm12-2pm",
		"Date": "2019-03-10 00:00:00"
	}
}
```