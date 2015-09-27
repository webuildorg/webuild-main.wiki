# Planned Archiecture

## Providers (Plugins)

### Repo Provider

```
RepoProvider

var repoProvider = RepoProvider.init(require(../config.json));

repoProvider.update(cb);

// returns an Array of type Repo;
repoProvider.list();

```

### Repo Object

```
function Repo () {
 return {
  'url': URL,
  'name': String,
  'description':String,
  'last_updated': Date,
  'stars', Number,
  'language', String,
  'is_valid': function(){
    // last_updated 
    // All fields exists and are of correct type
    // Strings cannot be empty
    return Boolean;
  }
 }
}

```

### Event Provider 

```
EventProvider

var eventProvider = EventProvider.init(config);

eventProvider.update(cb);

// returns an Array of type Event;
eventProvider = EventProvider.list();

```

### Event Object

```
function Event() {

 return {
  'id':String,
  'name':String,
  'description': String,
  'location': String,
  'url': URL,
  'group_name': String,
  'group_url' : URL,
  'start_time': Date,
  'end_time' : Date
  'duplicate_events': [Event, Event, ...],
  'formatted_time': function(){
     return String;
  },
  'is_valid': function(){
    // end_time > start_time
    // All fields exists and are of correct type
    // Strings cannot be empty
    return Boolean;
  },
  'provider': String
  
 }

}
```

## Endpoints

### Web - yeoman
- '/public'
- '/humans.txt'
- '/robots.txt'
- '/sitemap.xml'
- '/'

### OAuth - yeoman

- '/admin'
- '/callback'

### Calendar - yeoman

- '/cal'

### Redirect - yeoman

- '/check'

### API 

#### Repos - yeoman
- '/api/v1/repos'
- '/api/v1/repos/:language'

#### Events - yeoman
- '/api/v1/events'
- '/api/v1/check/:checkdate'

#### Updates - yeoman
- '/api/v1/repos/update'
- '/api/v1/events/update'
- '/api/v1/archives/update' - webuildsg

### Live API - webuildsg

- '/api/v1/podcasts'