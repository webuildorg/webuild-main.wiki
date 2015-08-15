# Planned Archiecture

## Providers (Plugins)

### Repo Provider

```
RepoProvider

// server - an Object of type Express
RepoProvider.init(require(../config.json), server);

RepoProvider.update();

// returns an Array of type Repo;
RepoProvider.list();

```

### Event Object

```
function Event() {

 return {
  'id':'',
  'name':'',
  'description': '',
  'location': '',
  'url': '',
  'group_name': '',
  'group_url' : '',
  'formatted_time': '',
  'start_time': '',
  'end_time' : ''
 }

}
```

### Event Provider 

```
EventProvider

EventProvider.init(config, server);

EventProvider.update();

// returns an Array of type Event;
EventProvider.list();

```

## Endpoints

### Web - webuildorg
- '/public'
- '/humans.txt'
- '/robots.txt'
- '/sitemap.xml'
- '/'

### OAuth - plugin

- '/admin'
- '/callback'

### Calendar - webuildorg

- '/cal'

### Redirect - webuildorg

- '/check'

### API - webuildorg

#### Repos
- '/api/v1/repos'
- '/api/v1/repos/:language'

#### Events
- '/api/v1/events'
- '/api/v1/check/:checkdate'

#### Updates 
- '/api/v1/repos/update'
- '/api/v1/events/update'
- '/api/v1/archives/update'

### Live API - webuildsg

- '/api/v1/podcasts'