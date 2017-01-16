# tvdbsimple.episode module

This module implements the Episode functionality of TheTVDb API. Allows to retrieve episode detailed info.

See [Episodes API section](https://api.thetvdb.com/swagger#!/Episodes)

## Classes

### `tvdbsimple.episode.Episode`

Episode class to retrieve detailed info about an episode.
Requires the episode id.



### Ancestors (in MRO)

    tvdbsimple.episode.Episode

    tvdbsimple.base.TVDB

    __builtin__.object



### Methods

#### `tvdbsimple.episode.__init__`(self, id, language='')

Initialize the episode class.

`id` is the TheTVDb episode id. You can also provide `language`, 
the language id you want to use to retrieve the info.

#### `tvdbsimple.episode.get_token`(self, forceNew=False)

Get the existing token or creates it if it doesn't exist.
        Returns the API token.

If `forceNew` is true  the function will do a new login to retrieve the token.

#### `tvdbsimple.episode.info`(self, language='')

Get the episode information of the episode and set its values to the local attributes.

You can set `language` with the language id to retrieve info in that specific language.

It returns a dictionary with all the episode info.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> ep = tvdb.Episode(5330530)
    >>> ep.imdbId
    'tt4701544'
```

#### `tvdbsimple.episode.refresh_token`(self)

Refresh the current token set in the module.

Returns the new obtained valid token for the API.
