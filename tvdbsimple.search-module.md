This module implements the Search functionality of TheTVDb API.
Allows to search for tv series in the db.

See [Search API section](https://api.thetvdb.com/swagger#!/Search)

## Classes

class `Search`
--------------

Class that allow to search for series with filters.



### Methods

#### `__init__`(self, id=0, user=None, key=None)

Initialize the base class.

You can provide `id` that is the item id used for url creation. You can also 
provide `user`, that is the username for login. 
You can also provide `key`, that is the userkey needed to 
authenticate with the user, you can find it in the 
[account info](http://thetvdb.com/?tab=userinfo) under account identifier., 
the language id you want to use to retrieve the info.

#### `get_token`(self, forceNew=False)

Get the existing token or creates it if it doesn't exist.
        Returns the API token.

If `forceNew` is true  the function will do a new login to retrieve the token.

#### `refresh_token`(self)

Refresh the current token set in the module.

Returns the new obtained valid token for the API.

#### `series`(self, name='', imdbId='', zap2itId='', language='')

Search series with the information provided.

You can set `name` to search for a series with that name. You can set `imdbId` 
to search a series with the provided imdb id. You can set `zap2itId` 
to search a series with the provided zap2it id. You can set `language` to 
retrieve the results with the provided language.

Returns a list series with basic information that matches your search.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> search = tvdb.Search()
    >>> reponse = search.series("doctor who 2005")
    >>> search.series[0]['seriesName']
    'Doctor Who (2005)'
```

#### `series_params`(self)

Return the available search params.

Returns:
    A dict respresentation of the JSON returned from the API.
