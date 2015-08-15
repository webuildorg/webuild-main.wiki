## Usage

```js

var wb = require('webuild-main');

wb(pathToConfig).start({port:4000});
// visit localhost:4000

```

## Config file

```json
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
     config: {
      version: '3.0.0',
      clientID: process.env.GITHUB_CLIENT_ID,
      clientSecret: process.env.GITHUB_CLIENT_SECRET,
      location: process.env.LOCATION || city,
      maxUsers: process.env.MAX_USERS || 1000,
      maxRepos: process.env.MAX_REPOS || 50,
      starLimit: process.env.STAR_LIMIT || 50,
      outfile: __dirname + '/cache.json'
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