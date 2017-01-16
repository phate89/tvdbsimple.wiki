This module implements the Updates functionality of TheTVDb API.
Allows to retrieve updated series in a timespan.

See [Updates API section](https://api.thetvdb.com/swagger#!/Updates)

## Classes

class `Updates`
--------------

Updates class to retrieve updated series in a timespan.
Requires `fromTime` that is the starting date of the updates.



### Methods

#### `__init__`(self, fromTime, toTime='', language='')

Initialize the Updates class.
`fromTime` is the epoch time to start your date range to search for.
You can set `toTime` to set the epoch time to end your date range. 
Must be one week from `fromTime`.
You can also set `language` with a language id to get the result 
in the specific language.

#### `get_token`(self, forceNew=False)

Get the existing token or creates it if it doesn't exist.
        Returns the API token.

If `forceNew` is true  the function will do a new login to retrieve the token.

#### `refresh_token`(self)

Refresh the current token set in the module.

Returns the new obtained valid token for the API.

#### `series`(self)

Get the series updated in the set time span (maximom one week from fromTime).

Returns a list of series updated in the timespan with basic info

#### `update_filters`(self, fromTime='', toTime='', language='')

Updates the filters for the updates class.

`fromTime` is the epoch time to start your date range to search for.
You can set `toTime` to set the epoch time to end your date range. 
Must be one week from `fromTime`.
You can also set `language` with a language id to get the result 
in the specific language.

#### `update_params`(self)

Get the filters available for the updated api.

Returns a list of filters available for updates.
