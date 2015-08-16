## Usage

```js

var wb = require('webuild-main');
var config = require('config');

wb.init(config);

wb.events();
wb.repos();
wb.updateEvents();
wb.updateRepos();
wb.cal();

```



## Config file

```js
 {
  location: city,
  city: city,
  country: country,
  symbol: locationSymbol,

  api_version: 'v1',
  apiUrl: 'https://webuild.sg/api/v1/',

  displayTimeformat: 'DD MMM YYYY, ddd, h:mm a',
  dateFormat: 'YYYY-MM-DD HH:mm Z',
  timezone: '+0800',
  timezoneInfo: 'Asia/Singapore',

  calendarTitle: 'We Build SG Events',
  domain: 'webuild.sg',

  eventProviders: [
   {
     name: 'facebook',
     type: 'facebook',
     config: {
       auth0: {
       domain: 'webuildsg.auth0.com',
       clientId: process.env.WEBUILD_AUTH0_CLIENT_ID,
       clientSecret: process.env.WEBUILD_AUTH0_CLIENT_SECRET
      }
     }
   },
   { 
     name: 'eventbrite',
     config: {
       token: process.env.EVENTBRITE_TOKEN,
       url: 'https://www.eventbriteapi.com/v3/events/search',
       categories: [
        '102',
        '119'
       ]  
      }
   },
   {
     name: 'meetup',
     type: 'meetup',
     config: {
      key: process.env.MEETUP_API_KEY,
      country: locationSymbol,
      state: locationSymbol,
      city: city,
      category_id: 34, // Tech category
      page: 500,
      fields: 'next_event'
     }
   }

  ],

  repoProviders: [
    {
     name: 'github', 
     type: 'github',
     config: {
      version: '3.0.0',
      clientID: process.env.GITHUB_CLIENT_ID,
      clientSecret: process.env.GITHUB_CLIENT_SECRET,
      location: city,
      maxUsers: 1000,
      maxRepos: 50,
      starLimit:50
    },
   }
  ]

  ignoreWordsInDuplicateEvents: [
    'meetup', 'group', 'event',

    'centre', 'center', 'tower', 'road',
    'avenue', 'ave',
    'building', 'city',
    'jalan', 'jln',
    'lane', 'ln',
    'street', 'st',
    'plaza', 'town', 'new',
    'level', 'floor',

    'first',
    'second',
    'third',

    'jan', 'january',
    'feb', 'february',
    'mar', 'march',
    'apr', 'april',
    'may',
    'jun', 'june',
    'jul', 'july',
    'aug', 'august',
    'sep', 'sept', 'september',
    'oct', 'october',
    'nov', 'november',
    'dec', 'december',
    '-',

    'mon', 'monday',
    'tue', 'tues', 'tuesday',
    'wed', 'wednesday',
    'thu', 'thurs', 'thursday',
    'fri', 'friday',
    'sat', 'saturday',
    'sun', 'sunday',

    'topic', 'create', 'talk', 'session', 'workshop', 'tell', 'share', 'coding', 'venue', 'about',

    'speaker', 'member',

    'a', 'i', 'will', 'be', 'who', 'want', 'or', 'have', 'if', 'go', 'of', 'with', 'from', 'for',

    'the', 'others', 'another', 'all',

    'your', 'you', 'our', 'you\'re', 'we\'re'
  ]
}
```