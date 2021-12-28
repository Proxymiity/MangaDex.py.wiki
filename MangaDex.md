<a name="MangaDex"></a>
### `MangaDexPy.MangaDex`
_Represents the MangaDex API Client._

Yields:

<a name="MangaDex.api"></a>
- `api` str  
  The URL of the MangaDex API.
<a name="MangaDex.net_api"></a>
- `net_api` str  
  The URL of the MangaDex Network API.
<a name="MangaDex.session"></a>
- `session` [Requests.Session](https://docs.python-requests.org/en/master/user/advanced/#session-objects)  
  The Session object used to store cookies and headers.
<a name="MangaDex.login_success"></a>
- `login_success` bool  
  Whether or not login has succeeded.
<a name="MangaDex.session_token"></a>
- `session_token` str  
  The Session token used by the MangaDex API to authenticate the user.
<a name="MangaDex.refresh_token"></a>
- `refresh_token` str  
  The Refresh token used to regenerate a Session token after it has expired.
<a name="MangaDex.rate_limit"></a>
- `rate_limit` float  
  The rate limit to apply to for loops. 0.2 means a request every 0.2 seconds, meaning 5 rqps. 0.25 is the default to stay safe.

***

<a name="MangaDex.login"></a>
##### `login(username: str, password: str)`
_Logs in to MangaDex using an username and a password.  
You might need to verify your email address in order to use the API or certain API calls, so bear that in mind if it isn't verified.  
Logging in isn't required, but some features requires that you do.  
Please note that the wrapper only sends credentials to MangaDex. Your credentials are never stored locally._  

Returns: `True` if successful.  
Raises: `LoginError` if credentials are invalid, `APIError` if something went wrong.  
Arguments:
- `username`: Your MangaDex username.
- `password`: Your MangaDex password.

***

<a name="MangaDex.login_token"></a>
##### `login_token(token: str)`
_Logs in to MangaDex using a refresh token._  

Returns: `True` if successful.  
Raises: `LoginError` if credentials are invalid, `APIError` if something went wrong.  
Arguments:
- `token`: A valid MangaDex refresh token.

***

<a name="MangaDex.logout"></a>
##### `logout()`
_Resets the `MangaDex` object._  

Returns: Nothing

***

<a name="MangaDex.refresh_session"></a>
##### `refresh_session(token: str = None)`
_Refreshes the session using the refresh token._  

Returns: `True` if successful.  
Raises: `LoginError` if token has expired, `APIError` if something went wrong.  
Arguments:
- `token`: The refresh token.

***

<a name="MangaDex.check_session"></a>
##### `check_session()`
_Checks if the stored Authorization token is still valid._  

Returns: `True` if the token is valid, `False` if it has expired  
Raises: `APIError` if something went wrong.  

***

<a name="MangaDex.get_manga"></a>
##### `get_manga(uuid: str, includes: list = None)`
_Gets a manga with the specified UUID._  

Returns: [`Manga`](https://github.com/Proxymiity/MangaDex.py/wiki/Manga#Manga)  
Raises:
- [`NoContentError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#NoContentError) when the UUID didn't return anything (404)
- [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError) as a generic error (500s, ...)

Arguments:
- `uuid`: The UUID of the Manga.
- `includes`: Relationships to populate (e.g. ['author', 'artist'] will give direct reference for Author and Artist in the Manga object)

***

<a name="MangaDex.get_chapter"></a>
##### `get_chapter(uuid: str, includes: list = None)`
_Gets a chapter with the specified UUID._  

Returns: [`Chapter`](https://github.com/Proxymiity/MangaDex.py/wiki/Chapter#Chapter)  
Raises:
- [`NoContentError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#NoContentError) when the UUID didn't return anything (404)
- [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError) as a generic error (500s, ...)

Arguments:
- `uuid`: The UUID of the Chapter.
- `includes`: Relationships to populate (e.g. ['scanlation_group', 'user'] will give direct reference for Group and User in the Chapter object)

***

<a name="MangaDex.get_chapters"></a>
##### `get_chapters(ids: Array[str], includes: list = None)`
_Gets a chapter with the specified UUID._  

Returns: Array[[`Chapter`](https://github.com/Proxymiity/MangaDex.py/wiki/Chapter#Chapter)]  
Raises:
- [`NoResultsError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#NoResultsError) when no objects were found (204)
- [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError) as a generic error (500s, ...)

Arguments:
- `ids`: A list of Chapter UUIDs.
- `includes`: Relationships to populate (e.g. ['scanlation_group', 'user'] will give direct reference for Group and User in Chapters objects)

***

<a name="MangaDex.get_manga_chapters"></a>
##### `get_manga_chapters(mg: Manga, params: dict = None, includes: list = None)`
_Gets all chapters associated with a specific Manga._  

Returns: Array[[`Chapter`](https://github.com/Proxymiity/MangaDex.py/wiki/Chapter#Chapter)]  
Raises:
- [`NoResultsError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#NoResultsError) when no objects were found (204)
- [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError) as a generic error (500s, ...)

Arguments:
- `mg`: [Manga](https://github.com/Proxymiity/MangaDex.py/wiki/Manga#Manga)
- `params`: Custom dictionary of parameters to pass to the search utility.
- `includes`: Relationships to populate (e.g. ['scanlation_group', 'user'] will give direct reference for Group and User in Chapters objects)

***

<a name="MangaDex.get_manga_covers"></a>
##### `get_manga_covers(mg: Manga, params: dict = None)`
_Gets all covers associated with a specific Manga._  

Returns: Array[[`Cover`](https://github.com/Proxymiity/MangaDex.py/wiki/Cover#Cover)]  
Raises:
- [`NoResultsError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#NoResultsError) when no objects were found (204)
- [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError) as a generic error (500s, ...)

Arguments:
- `mg`: [Manga](https://github.com/Proxymiity/MangaDex.py/wiki/Manga#Manga)
- `params`: Custom dictionary of parameters to pass to the search utility.

***

<a name="MangaDex.get_cover"></a>
##### `get_cover(uuid: str)`
_Gets a cover with the specified UUID._  

Returns: [`Cover`](https://github.com/Proxymiity/MangaDex.py/wiki/Cover#Cover)  
Raises:
- [`NoContentError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#NoContentError) when the UUID didn't return anything (404)
- [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError) as a generic error (500s, ...)

Arguments:
- `uuid`: The UUID of the Cover.

***

<a name="MangaDex.read_chapter"></a>
##### `read_chapter(ch: Chapter, force_443: bool = False)`
_Pulls a chapter from the MD@H Network. [more info](https://github.com/Proxymiity/MangaDex.py/wiki/Servers)_  

Returns: [`NetworkChapter`](https://github.com/Proxymiity/MangaDex.py/wiki/Network#NetworkChapter)  
Raises: [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError)  
Arguments:
- `ch`: [Chapter](https://github.com/Proxymiity/MangaDex.py/wiki/Chapter#Chapter)
- `force_443`: Forces the backend to get a node with the standard HTTPS port

***

<a name="MangaDex.network_report"></a>
##### `network_report(url: str, success: bool, cache_header: bool, req_bytes: int, req_duration: int)`
_Reports statistics for a chapter pulled from the MD@H Network. [more info](https://github.com/Proxymiity/MangaDex.py/wiki/Servers)_  

Returns: `True` on success  
Raises: [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError)  
Arguments:
- `url`: The full URL of the retrieved image.
- `success`: Whether or not the image was retrieved successfully.
- `cache_header`: Whether or not the X-Cache header returned HIT.
- `req_bytes`: Bytes transferred during the request.
- `req_duration`: The duration of the request.

***

<a name="MangaDex.get_group"></a>
##### `get_group(uuid: str, includes: list = None)`
_Gets a group with the specified UUID._  

Returns: [`Group`](https://github.com/Proxymiity/MangaDex.py/wiki/Group#Group)  
Raises:
- [`NoContentError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#NoContentError) when the UUID didn't return anything (404)
- [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError) as a generic error (500s, ...)

Arguments:
- `uuid`: The UUID of the Group.
- `includes`: Relationships to populate (e.g. ['scanlation_group', 'user'] will give direct reference for Group and User in Chapters objects)

***

<a name="MangaDex.get_user"></a>
##### `get_user(uuid: str = 'me')`
_Gets an user with the specified UUID._  

Returns: [`User`](https://github.com/Proxymiity/MangaDex.py/wiki/User#User)  
Raises:
- [`NoContentError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#NoContentError) when the UUID didn't return anything (404)
- [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError) as a generic error (500s, ...)

Arguments:
- `uuid`: The UUID of the User. Leave empty to select the currently logged in user.

***

<a name="MangaDex.get_user_list"></a>
##### `get_user_list(limit: int = 100)`
_Gets the current user's list._  
**You must be logged in to use this call.**  

Returns: Array[[`Manga`](https://github.com/Proxymiity/MangaDex.py/wiki/Manga#Manga), ...]  
Raises:
- [`NotLoggedInError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#NotLoggedInError) when no user is logged in (!=login_success)
- [`NoResultsError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#NoResultsError) when no objects were found (204)
- [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError) as a generic error (500s, ...)

Arguments:
- `limit`: How much Mangas to retrieve. Note that each multiple of 100 will make a new request to the API, bear that in mind when it comes to ratelimiting.

***

<a name="MangaDex.get_user_updates"></a>
##### `get_user_updates(limit: int = 100, params: dict = None)`
_Gets the current user's manga feed._  
**You must be logged in to use this call.**  

Returns: Array[[`Chapter`](https://github.com/Proxymiity/MangaDex.py/wiki/Chapter#Chapter), ...]  
Raises:
- [`NotLoggedInError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#NotLoggedInError) when no user is logged in (!=login_success)
- [`NoResultsError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#NoResultsError) when no objects were found (204)
- [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError) as a generic error (500s, ...)

Arguments:
- `limit`: How much Chapters to retrieve. Note that each multiple of 100 will make a new request to the API, bear that in mind when it comes to ratelimiting.
- `params`: Custom dictionary of parameters to pass to the search utility.

***

<a name="MangaDex.get_author"></a>
##### `get_author(uuid: str)`
_Gets an author/artist with the specified UUID._  
Note: authors and artists are the same API-wise

Returns: [`Author`](https://github.com/Proxymiity/MangaDex.py/wiki/Author#Author)  
Raises:
- [`NoContentError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#NoContentError) when the UUID didn't return anything (404)
- [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError) as a generic error (500s, ...)

Arguments:
- `uuid`: The UUID of the Author.

***

<a name="MangaDex.get_artist"></a>
##### `get_artist(uuid: str)`
_Alias for get_author() above._

***

<a name="MangaDex.transform_ids"></a>
##### `transform_ids(obj: str, content: Array[str])`
_Transforms legacy IDs to UUIDs._  

Returns: Array{int: str, ...}  
Raises: [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError)  
Arguments:
- `obj`: What to convert (can be either 'manga', 'chapter', 'group', 'tag').
- `content`: An array of legay IDs.

***

<a name="MangaDex.search"></a>
##### `search(obj: str, params: dict, limit: int = 100)`
_Searches an object through the API._  

Returns: Array[Object]  
Raises:
- [`NoResultsError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#NoResultsError) when no objects were found (204)
- [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError) as a generic error (500s, ...)

Arguments:
- `obj`: Object to search (can be either 'manga', 'chapter', 'group', 'author', 'cover', 'user').
- `params`: Parameters to pass to the search utility.
- `limit`: How much objects to retrieve. Note that each multiple of 100 will make a new request to the API, bear that in mind when it comes to ratelimiting.

***

<a name="MDException"></a>
### `MangaDexPy.MDException`
Base class for exceptions.

<a name="APIError"></a>
### `MangaDexPy.APIError -> MDException`
Represents an API Error.

Yields:
<a name="APIError.status"></a>
- `status` int  
  The HTTP code returned by the request made to the API.
<a name="APIError.data"></a>
- `data` dict(Response)/str  
  Data representing what happened with the API. Can be a dictionary.

Underlying errors:
  <a name="NoContentError"></a>
- ### `MangaDexPy.NoContentError -> APIError`
  Represents a 404 NOT FOUND status returned by the API.

  <a name="LoginError"></a>
- ### `MangaDexPy.LoginError -> APIError`
  'Logging in failed'-type error.

<a name="NotLoggedInError"></a>
### `MangaDexPy.NotLoggedInError -> MDException`
'Logging in failed'-type error.

<a name="NoResultsError"></a>
### `MangaDexPy.NoResultsError -> MDException`
A search request returned nothing.
