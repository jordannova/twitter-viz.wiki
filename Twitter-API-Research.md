[Twitter Application Authentication](https://dev.twitter.com/oauth/application-only)

The application-only auth flow follows these steps:

- An application encodes its consumer key and secret into a specially encoded set of credentials.
- An application makes a request to the POST oauth2 / token endpoint to exchange these credentials for a bearer token.
- When accessing the REST API, the application uses the bearer token to authenticate.

[Twitter User Authentication - Passport](https://github.com/jaredhanson/passport-twitter)
- easy login using passport node module


[Tweet Object Documentation](https://dev.twitter.com/overview/api/tweets)
- .coordinates = Location by coordinates
```javascript
"coordinates":
{
    "coordinates":
    [
        -75.14310264,
        40.05701649
    ],
    "type":"Point"
}
```
- .place = more specific geographic information "place":
```json
"place":
{
    "attributes":{},
     "bounding_box":
    {
        "coordinates":
        [[
                [-77.119759,38.791645],
                [-76.909393,38.791645],
                [-76.909393,38.995548],
                [-77.119759,38.995548]
        ]],
        "type":"Polygon"
    },
     "country":"United States",
     "country_code":"US",
     "full_name":"Washington, DC",
     "id":"01fbe706f872cb32",
     "name":"Washington",
     "place_type":"city",
     "url": "http://api.twitter.com/1/geo/id/01fbe706f872cb32.json"
}
```

- .text = the text of the tweet
```javascript
"text":"Tweet Button, Follow Button, and Web Intents javascript now support SSL http:\/\/t.co\/9fbA0oYy ^TS"
```

[Search Parameters](https://dev.twitter.com/rest/reference/get/search/tweets)

[Twitter Rate Limits (every 15 minutes execute # of searches)](https://dev.twitter.com/rest/public/rate-limits)

[Working Through Multiple Pages of Results](https://dev.twitter.com/rest/public/timelines)

* Applications which use both the max_id and since_id parameters correctly minimize the amount of redundant data they fetch and process, while retaining the ability to iterate over the entire available contents of a timeline.
* use since_id and max_id 
* var max_id = tweets.search_metadata.max_id
* var since_id = tweets[99].id