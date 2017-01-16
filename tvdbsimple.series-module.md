This module implements the Series functionality of TheTVDb API.
Allows to retrieve series info, actors, basic episodes info and images.

See [Series API section](https://api.thetvdb.com/swagger#/Series)

## Classes

class `Series`
--------------

Series class to retrieve all the info about a series.
Requires the series id.



### Instance variables

#### `Episodes`

Allows to retrieve episodes info.

#### `Images`

Allows to retrieve images info.



### Methods

#### `__init__`(self, id, language='')

Initialize the series class.
`id` is the TheTVDb series id. You can also provide `language`, 
the language id you want to use to retrieve the info.

#### `actors`(self, language='')

Get the actors for the show id and sets them to 
`actors` the attributes.

You also provide `language`, the language id you want to use 
to retrieve the info.

Returns a list of actors with their info.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> show = tvdb.Series(78804)
    >>> response = show.actors()
    >>> show.actors[0]['name']
    u'David Tennant'
```

#### `get_token`(self, forceNew=False)

Get the existing token or creates it if it doesn't exist.
        Returns the API token.

If `forceNew` is true  the function will do a new login to retrieve the token.

#### `info`(self, language='')

Get the basic show information for a specific show id and sets 
them to the attributes.

You also provide `language`, the language id you want to use 
to retrieve the info.

Returns a dict with the series info

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> show = tvdb.Series(78804)
    >>> response = show.info()
    >>> show.seriesName
    'Doctor Who (2005)'
```

#### `refresh_token`(self)

Refresh the current token set in the module.

Returns the new obtained valid token for the API.

class `Series_Episodes`
--------------

Class needed to organize series episodes. Allow to retrieve basic 
info episodes for the series.
Requires the series id.



### Methods

#### `__init__`(self, id, language='', **kwargs)

Initialize the class.

`id` is the TheTVDb series id.
You can  provide `language`, the language id you want to use to 
retrieve the info.
You can  provide `absoluteNumber` to get only episodes with the 
provided absolute number.
You can  provide `airedSeason` to get only episodes with the 
provided aired season number.
You can  provide `airedEpisode` to get only episodes with the 
provided aired episode number.
You can  provide `dvdSeason` to get only episodes with the 
provided dvd season number.
You can  provide `dvdEpisode` to get only episodes with the 
provided dvd episode number.
You can  provide `imdbId` to get only episodes with the 
provided imdb id.

#### `all`(self)

Get the full episode list with basic details for a specific show id.

Returns a list of episodes with basic info.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> showeps = tvdb.Series_Episodes(78804)
    >>> response = showeps.all()
    >>> showeps.episodes[0]['episodeName']
    'Rose'
```

#### `get_token`(self, forceNew=False)

Get the existing token or creates it if it doesn't exist.
        Returns the API token.

If `forceNew` is true  the function will do a new login to retrieve the token.

#### `page`(self, page)

Get the episode list for a specific page of a show id.
`page` is the page number of the episodes list to retrieve

Returns a list episodes with basic info.

#### `pages`(self)

Get the number of episode pages for filtered episodes of a specific show id.

Returns the integer number of pages for filtered episodes of the show.

#### `query_params`(self)

Get the query parameters allowed for a specific show id.

Returns a dict with all the filters allowed.

#### `refresh_token`(self)

Refresh the current token set in the module.

Returns the new obtained valid token for the API.

#### `summary`(self)

Get the episodes summary for a specific show id and sets 
them to their attributes.

Returns a dict with a summary of the episodes.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> showeps = tvdb.Series_Episodes(78804)
    >>> response = showeps.summary()
    >>> showeps.airedEpisodes
    '267'
```

#### `update_filters`(self, **kwargs)

Set the filters for the episodes of the specific show id.

You can  provide `absoluteNumber` to get only episodes with the 
provided absolute number.
You can  provide `airedSeason` to get only episodes with the 
provided aired season number.
You can  provide `airedEpisode` to get only episodes with the 
provided aired episode number.
You can  provide `dvdSeason` to get only episodes with the 
provided dvd season number.
You can  provide `dvdEpisode` to get only episodes with the 
provided dvd episode number.
You can  provide `imdbId` to get only episodes with the 
provided imdb id.

class `Series_Images`
--------------

Class needed to organize series images. Allow to retrieve all 
the types of images of a series.
Requires the series id.

    language: (optional) language to request.
    resolution: (optional) image resolution.
    subKey: (optional) subkey research.



### Methods

#### `__init__`(self, id, language='', **kwargs)

Initialize the class.

`id` is the TheTVDb series id.
You can  provide `language`, the language id you want to use to 
retrieve the info.
You can  provide `reqolution` to get only episodes with the 
provided resolution.
You can  provide `subKey` to get only episodes with the 
provided subKey.

#### `all`(self, language='')

Get all the images for a specific show and sets it to `images` attribute.
It needs to have at least one filter set.

You can  provide `language`, the language id you want to use to 
retrieve the info.

Returns a list of images.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> showimgs = tvdb.Series_Images(78804, resolution='1280x720')
    >>> response = showimgs.all()
    >>> showimgs.images[0]['resolution']
    '1280x720'
```

#### `fanart`(self, language='')

Get the fanarts for a specific show.

You can  provide `language`, the language id you want to use to 
retrieve the info.

Returns a list of fanarts.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> showimgs = tvdb.Series_Images(78804)
    >>> response = showimgs.fanart()
    >>> showimgs.fanart[0]['resolution']
    '1280x720'
```

#### `get_token`(self, forceNew=False)

Get the existing token or creates it if it doesn't exist.
        Returns the API token.

If `forceNew` is true  the function will do a new login to retrieve the token.

#### `poster`(self, language='')

Get the posters for a specific show.

You can  provide `language`, the language id you want to use to 
retrieve the info.

Returns a list of posters.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> showimgs = tvdb.Series_Images(78804)
    >>> response = showimgs.poster()
    >>> showimgs.poster[0]['resolution']
    '680x1000'
```

#### `query_params`(self)

Get the query parameters allowed for a specific show id.

Returns:
    A dict respresentation of the JSON returned from the API.

#### `refresh_token`(self)

Refresh the current token set in the module.

Returns the new obtained valid token for the API.

#### `season`(self, language='')

Get the season images for a specific show.

You can  provide `language`, the language id you want to use to 
retrieve the info.

Returns a list of season images.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> showimgs = tvdb.Series_Images(78804)
    >>> response = showimgs.season()
    >>> showimgs.season[0]['thumbnail']
    '_cache/seasons/34391-1.jpg'
```

#### `seasonwide`(self, language='')

Get the seasonwide images for a specific show.

You can  provide `language`, the language id you want to use to 
retrieve the info.

Returns a list of seasonwide images.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> showimgs = tvdb.Series_Images(78804)
    >>> response = showimgs.seasonwide()
    >>> showimgs.seasonwide[0]['thumbnail']
    '_cache/seasonswide/78804-1.jpg'
```

#### `series`(self, language='')

Get the series images for a specific show.

You can  provide `language`, the language id you want to use to 
retrieve the info.

Returns a list of series images.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> showimgs = tvdb.Series_Images(78804)
    >>> response = showimgs.series()
    >>> showimgs.series[0]['thumbnail']
    '_cache/text/34391.jpg'
```

#### `summary`(self)

Get the images summary for a specific show id and sets 
them to `summary` attributes.

Returns a dict with a summary of the images.

For example

```python
    >>> import tvdbsimple as tvdb
    >>> tvdb.KEYS.API_KEY = 'YOUR_API_KEY'
    >>> showimgs = tvdb.Series_Images(78804)
    >>> response = showimgs.summary()
    >>> showimgs.summary['poster']
    53
```

#### `update_filters`(self, **kwargs)

Set the filters for the episodes of the specific show id.

You can  provide `language`, the language id you want to use to 
retrieve the info.
You can  provide `reqolution` to get only episodes with the 
provided resolution.
You can  provide `subKey` to get only episodes with the 
provided subKey.
