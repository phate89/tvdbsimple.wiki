This module implements the Language functionality of TheTVDb API.
Allows to retrieve the languages list and info.

See [Languages API section](https://api.thetvdb.com/swagger#!/Languages)

## Classes

class `Languages`
--------------

Languages class to retrieve the languages list and info.



### Class variables

#### `LANGUAGES`



### Methods

#### `__init__`(self, id=0, user=None, key=None)

Initialize the base class.

You can provide `id` that is the item id used for url creation. You can also 
provide `user`, that is the username for login. 
You can also provide `key`, that is the userkey needed to 
authenticate with the user, you can find it in the 
[account info](http://thetvdb.com/?tab=userinfo) under account identifier., 
the language id you want to use to retrieve the info.

#### `all`(self)

Get the full languages list and set it to all attribute.

Returns a list of languages with their info.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> lng = tvdb.Languages()
    >>> response = lng.all()
    >>> lng.all[0]['englishName']
    'Chinese'
```

#### `get_token`(self, forceNew=False)

Get the existing token or creates it if it doesn't exist.
        Returns the API token.

If `forceNew` is true  the function will do a new login to retrieve the token.

#### `language`(self, id)

Get the language info for a specific language id.

`id` is the specific language id to retrieve.

Returns a dict rwith all the language info.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> lng = tvdb.Languages()
    >>> response = lng.language(7)
    >>> response['englishName']
    'English'
```

#### `refresh_token`(self)

Refresh the current token set in the module.

Returns the new obtained valid token for the API.
