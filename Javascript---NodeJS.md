##Using the API with Javascript

First step is to [create an account](api.keywordmeme.com) so you get access to your API token.
Then make a fetch request, get a query id, and poll on it until the query resolves.

### Using jQuery
```javascript
var token = "myToken";
var word = "bananas"; // Your search term
var query_token;
$.getJSON('http://api.keywordmeme.com/v1/fetch?api_token=' + token + '&q=' + word, function (data)
    {
        console.log(data);
        query_token = data.query_token;
        console.log(data.query_token);
    });
``` 

Then you can use your query token to poll until the query has resolved.

```javascript
var result;
function pollStatus() {
    $.getJSON('http://api.keywordmeme.com/v1/fetch?query_token=' + query_token + '&api_token=' + token, function(data) {
        if (data[0] && data[0].status == "success") {
            result = data;
            console.log('Api Result ready !');
            return;
        }
        setTimeout(pollStatus, 2000);
    });
}
pollStatus();
```


### NodeJS

On server side you can use the npm package `request-promise` and `async`

```javascript
var rp = require('request-promise');
var asycn = require('async');
var endPoint = "http://api.keywordmeme.com/v1/fetch?api_token=" + token;
var term = 'banana';

// Getting a query ID.
function getQueryId(callback)
{
   var options = {
       uri: endPoint + '&interval_records=300&create_blank_interval=0&interval_window=0&q=' + term,
       method: 'GET',
       transform: function(body) {
           return JSON.parse(body)
       }
   }
   rp(options).then(function(data) {
        callback(null,data.query_token); //Pass query_token to the 2nd waterfall function.
    },
    function() {
           callback('Getting query_token fail', true); //Report failure to async.
       });
}

// Poll query_token until it resolves
function pollStatus(query_token,callback)
{
    var options = {
        uri: endPoint + '&query_token=' + query_token,
        method: 'GET',
        transform: function(body) {
            return JSON.parse(body)
        }
    }
    rp(options).then(function(data) {
     var status = data[0].status;
     console.log('Status:',status);
     if (data[0] && data[0].status == "success") {
               callback(null,data); //Pass final data to async
           }
           else if (data[0].status == "failed")
           {
            callback('Fetching Failed',true); //Callback with error to async
            return;
           }
           else {
             setTimeout(function() {
                 pollStatus(query_token,callback); //Polling again.
             }, 4000);
         }
     },
     function() {
              callback('Getting query_token fail', true); //Report failure to async.
          });
}

// Will execute, getQueryId then pass it result to pollStatus.
async.waterfall([getQueryId,pollStatus],function(err,result){
    if (!err){
        console.log(result); //Final JSON
    }
    else
    {
        console.log('Error',err);
    }
});
```