# tvdbsimple.keys module

This module implements the keys class of tvdbsimple.

## Classes

class `keys`
--------------

The class is needed to hold the api key value and the token value.



### Class variables

#### `API_KEY`

It's the TheTVDb api key needed for the api access. The developer must fill it.

#### `API_TOKEN`

Contains the TheTVDb token used for authenticating api requests. The developer might provide a valid one.

If a request fails the module will get a new token automatically upating it.
