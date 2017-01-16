This module implements the User functionality of TheTVDb API.
Allows to retrieve, add and delete user favorites and ratings.

See [Users API section](https://api.thetvdb.com/swagger#!/Users)

## Classes

class `User`
--------------

User class to retrieve, add and delete user favorites and ratings.
Requires username and user-key.



### Instance variables

#### `Ratings`

Allows to retrieve, add and delete user ratings.



### Methods

#### `__init__`(self, user, key)

Initialize the User class.

`user` is the username for login. `key` is the userkey needed to 
authenticate with the user, you can find it in the 
[account info](http://thetvdb.com/?tab=userinfo) under account identifier.

#### `add_favorite`(self, id)

Add a series to user favorite series from its series id.

`id` is the series id you want to add to favorites.

Returns the updated list of the favorite series ids.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> user = tvdb.User('username', 'userkey')
    >>> response = user.add_favorite(78804)
    >>> response[-1]
    '78804'
```

#### `delete_favorite`(self, id)

Delete a series from user favorite series from its series id.

`id` is the series id you want to delete from favorites.

Returns the updated list of the favorite series ids.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> user = tvdb.User('username', 'userkey')
    >>> response = user.delete_favorite(78804)
    >>> response[-1]
    '73545'
```

#### `favorites`(self)

Get the a list of the favorite series of the user and
sets it to `favorites` attribute.

Returns a list of the favorite series ids.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> user = tvdb.User('username', 'userkey')
    >>> response = user.favorites()
    >>> user.favorites[0]
    '73545'
```

#### `get_token`(self, forceNew=False)

Get the existing token or creates it if it doesn't exist.
        Returns the API token.

If `forceNew` is true  the function will do a new login to retrieve the token.

#### `info`(self)

Get the basic user info and set its values to local attributes.

Returns a dict with all the information of the user.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> user = tvdb.User('username', 'userkey')
    >>> response = user.info()
    >>> user.userName
    'username'
```

#### `refresh_token`(self)

Refresh the current token set in the module.

Returns the new obtained valid token for the API.

class `User_Ratings`
--------------

Class needed to organize user ratings. Allows to retrieve, add and delete user ratings.

Requires username and user-key.



### Methods

#### `__init__`(self, user, key, **kwargs)

Initialize the class.

`user` is the username for login. `key` is the userkey needed to 
authenticate with the user, you can find it in the 
[account info](http://thetvdb.com/?tab=userinfo) under account identifier.
It's possible to provide `itemType` that filters ratings by type. 
Can be either 'series', 'episode', or 'banner'.

#### `add`(self, type, id, rating)

Add a new rating to the user's ratings..

`type` is the item type of the item you want to rate. Can be either 
'series', 'episode', or 'image'.
`id` is the ID of the item that you want to rate.
`rating` is the `integer` rating you want to set.

Returns a list with the new updated rating.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> rtn = tvdb.User_Ratings('username', 'userkey')
    >>> response = rtn.add('series', 78804, 8)
```

#### `all`(self)

Get the full rating list filtered for the user and adds it
to the `ratings` attribute.

Returns a list of ratings info.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> rtn = tvdb.User_Rating('phate89', '3EF7CF9BBC8BB430')
    >>> response = rtn.all()
    >>> rtn.ratings[0]['ratingType']
    'episode'
```

#### `delete`(self, type, id)

Delete an existing user's rating..

`type` is the item type of the item rating you want to delete. Can be either 
'series', 'episode', or 'image'.
`id` is the ID of the item rating that you want to delete.

Returns an empty dictionary.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> rtn = tvdb.User_Ratings('username', 'userkey')
    >>> response = rtn.delete('series', 78804)
```

#### `get_token`(self, forceNew=False)

Get the existing token or creates it if it doesn't exist.
        Returns the API token.

If `forceNew` is true  the function will do a new login to retrieve the token.

#### `page`(self, page)

Get the rating list for a specific page for the user.

`page` is the rating page number.

Returns a list ratings available in the page.

#### `pages`(self)

Get the number of rating pages available for filtered ratings of the specific user.

Returns the number of rating pages available with current filters.

#### `query_params`(self)

Get the query parameters allowed for filtering and set it to `query_params` attribute.

Returns a list of parameters you can set to filters.

#### `refresh_token`(self)

Refresh the current token set in the module.

Returns the new obtained valid token for the API.

#### `update_filters`(self, **kwargs)

Set the filters for the user rating.

It's possible to provide `itemType` that filters ratings by type. 
Can be either 'series', 'episode', or 'banner'.
