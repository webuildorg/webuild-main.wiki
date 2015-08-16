```js
"use strict";
var config = require('./config.js');
var wb = require('webuild-main').init(config);

var app = express();

app.get('/api/v1/events', cors(), function(req, res) {
  res.send(wb.events());
});

app.get('/api/v1/events/:checkdate', cors(), function(req, res) {
  res.send(wb.events({
  	checkdate: params.checkdate
  }));
});

app.get('/api/v1/repos', cors(), function(req, res) {
  res.send(wb.repos());
});

app.get('/api/v1/repos/:language', cors(), function(req, res) {
  res.send(wb.repos({
  	language: params.language
  }));
});

app.get('/cal', cors(), function(req, res) {
  res.send(wb.cal());
});

app.get('/api/v1/repos/update', cors(), function(req, res) {
  res.send(wb.updateRepos());
});

app.put('/api/v1/events/update', cors(), function(req, res) {
  res.send(wb.updateEvents());
});

app.get('/api/v1/events/remove/:id', cors(), function(req, res) {
  res.send(wb.removeEvents({
  	id: params.id
  }));
});
```