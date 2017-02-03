Twitter Application Only OAuth Flow
[Twitter Application Authentication](https://dev.twitter.com/oauth/application-only)

The application-only auth flow follows these steps:

- An application encodes its consumer key and secret into a specially encoded set of credentials.
- An application makes a request to the POST oauth2 / token endpoint to exchange these credentials for a bearer token.
- When accessing the REST API, the application uses the bearer token to authenticate.