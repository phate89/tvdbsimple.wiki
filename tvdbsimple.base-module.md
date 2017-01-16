# tvdbsimple.base

This module implements the base class of tvdbsimple.

Handle automatically login, token creation and response basic stripping.

[See Authentication API section](https://api.thetvdb.com/swagger#!/Authentication)

## Classes

### `tvdbsimple.base.APIKeyError`

Missing API key exception class in case of missing api



#### Ancestors (in MRO)

    tvdbsimple.base.APIKeyError

    exceptions.Exception

    exceptions.BaseException

    __builtin__.object



#### Class variables

###### `tvdbsimple.base.args`

###### `tvdbsimple.base.message`

### `tvdbsimple.base.AuthenticationError`

Authentication exception class for authentication errors



#### Ancestors (in MRO)

    tvdbsimple.base.AuthenticationError

    exceptions.Exception

    exceptions.BaseException

    __builtin__.object



#### Class variables

###### `tvdbsimple.base.args`

###### `tvdbsimple.base.message`

### `tvdbsimple.base.TVDB`

Basic Authentication class for API key, login and token automatic handling functionality.

[See Authentication API section](https://api.thetvdb.com/swagger#!/Authentication)



#### Ancestors (in MRO)

    tvdbsimple.base.TVDB

    __builtin__.object



#### Descendents

    tvdbsimple.search.Search

    tvdbsimple.series.Series

    tvdbsimple.series.Series_Episodes

    tvdbsimple.series.Series_Images

    tvdbsimple.languages.Languages

    tvdbsimple.episode.Episode

    tvdbsimple.updates.Updates

    tvdbsimple.user.User

    tvdbsimple.user.User_Ratings



#### Instance variables

###### `tvdbsimple.base.USER`

Stores username if available

###### `tvdbsimple.base.USER_KEY`

Stores user-key if available



#### Methods

###### `tvdbsimple.base.__init__`(self, id=0, user=None, key=None)

Initialize the base class.

You can provide `id` that is the item id used for url creation. You can also 
provide `user`, that is the username for login. 
You can also provide `key`, that is the userkey needed to 
authenticate with the user, you can find it in the 
[account info](http://thetvdb.com/?tab=userinfo) under account identifier., 
the language id you want to use to retrieve the info.

###### `tvdbsimple.base.get_token`(self, forceNew=False)

Get the existing token or creates it if it doesn't exist.
        Returns the API token.

If `forceNew` is true  the function will do a new login to retrieve the token.

###### `tvdbsimple.base.refresh_token`(self)

Refresh the current token set in the module.

Returns the new obtained valid token for the API.
