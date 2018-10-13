## What is Twitter API?

Twitter API allows developers to control and observe Twitter programmatically. 
By using the API, search Tweets, filter real-time Tweets, manage an account, manage direct messages, embed Tweets to a website, and manage the ads.

These sub-APIs are free to use at a certain point. For larger operations, Twitter charges money to use the APIs further.

*** 

## Using Twitter Basic Authentication on Python

The `python-oauth2` library handles the heavy lifting of signing requests for you and is an assembly of many peoples work. The readme gives some more examples of ways to interface with the Twitter API.

```python
def oauth_req(url, key, secret, http_method="GET", post_body=””, http_headers=None):
    consumer = oauth2.Consumer(key=CONSUMER_KEY, secret=CONSUMER_SECRET)
    token = oauth2.Token(key=key, secret=secret)
    client = oauth2.Client(consumer, token)
    resp, content = client.request( url, method=http_method, body=post_body, headers=http_headers )
    return content

home_timeline = oauth_req( 'https://api.twitter.com/1.1/statuses/home_timeline.json', 'abcdefg', 'hijklmnop' )
```