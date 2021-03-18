<a name="MangaDex"></a>
### `MangaDexPy.MangaDex`
Represents the MangaDex API Client.

***

<a name="MangaDex.login"></a>
##### `login(username: str, password: str)`
_Logs in to MangaDex using an username and a password.  
You might need to verify your email address in order to use the API or certain API calls, so bear that in mind if it isn't verified.  
Logging in isn't required, but you will have limited access to the API._  

Returns: `True` if successful.  
Raises: `LoginError` if failed.  
Arguments:
- `username`: Your MangaDex username
- `password`: Your MangaDex password

***

<a name="MangaDex.logout"></a>
##### `logout()`
_Resets the current `MangaDex.session`. (Basically, this wipes cookies.)_  

Returns: Nothing

***

<a name="MangaDex.get_manga"></a>
##### `get_manga(id_: int, full: bool = False)`
_Gets a manga with the specified ID._  

Returns: [`Manga`](https://github.com/Proxymiity/MangaDex.py/wiki/Manga#Manga)  
Raises: [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError)  
Arguments:
- `id_`: The ID of the Manga
- `full`: Whether or not to populate [`Manga.chapters`](https://github.com/Proxymiity/MangaDex.py/wiki/Manga#Manga.chapters)

***

<a name="MangaDex.get_chapter"></a>
##### `get_chapter(id_: int, low_quality=False, mark_read=False)`
_Gets a chapter with the specified ID._  

Returns: [`Chapter`](https://github.com/Proxymiity/MangaDex.py/wiki/Chapter#Chapter)  
Raises: [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError)  
Arguments:
- `id_`: The ID of the Chapter
- `low_quality`: Whether or not to use low quality images in [`Chapter.pages`](https://github.com/Proxymiity/MangaDex.py/wiki/Chapter#Chapter.pages), default: False
- `mark_read`: Whether or not to mark the chapter as read when executing

***

<a name="MangaDex.get_group"></a>
##### `get_group(id_: int, full=False)`
_Gets a group with the specified ID._  

Returns: [`Group`](https://github.com/Proxymiity/MangaDex.py/wiki/Group#Group)  
Raises: [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError)  
Arguments:
- `id_`: The ID of the Group
- `full`: Whether or not to populate [`Group.chapters_uploaded`](https://github.com/Proxymiity/MangaDex.py/wiki/Group#Group.chapters_uploaded) and [`Group.collabs`](https://github.com/Proxymiity/MangaDex.py/wiki/Group#Group.collabs)

***

<a name="MangaDex.get_user"></a>
##### `get_user(id_: int = 0, full=False)`
_Gets an user with the specified ID._  

Returns: [`User`](https://github.com/Proxymiity/MangaDex.py/wiki/User#User)  
Raises: [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError)  
Arguments:
- `id_`: The ID of the User. Use `0` to select the User currently logged in.
- `full`: Whether or not to populate [`User.chapters_uploaded`](https://github.com/Proxymiity/MangaDex.py/wiki/User#User.chapters_uploaded) and [`User.groups`](https://github.com/Proxymiity/MangaDex.py/wiki/User#User.groups)

***

<a name="MangaDex.get_user_settings"></a>
##### `get_user_settings(id_: int = 0)`
_Gets an user's settings with the specified ID.  
Note: Permissions are enforced when using this call._  
**You must be logged in to use this call.**  

Returns: [`UserSettings`](https://github.com/Proxymiity/MangaDex.py/wiki/User#UserSettings)  
Raises: [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError)  
Arguments:
- `id_`: The ID of the User. Use `0` to select the User currently logged in.

***

<a name="MangaDex.get_user_list"></a>
##### `get_user_list(id_: int = 0, follow_type: int = 0, hentai_mode: int = 1)`
_Gets an user's list with the specified ID.  
Note: Permissions are enforced when using this call._  
**You must be logged in to use this call.**  

Returns: Array[[`UserFollow`](https://github.com/Proxymiity/MangaDex.py/wiki/User#UserFollow), ...]  
Raises: [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError)  
Arguments:
- `id_`: The ID of the User. Use `0` to select the User currently logged in.
- `follow_type`: The [type of follow](https://github.com/Proxymiity/MangaDex.py/wiki/Types#Follow-Type) to get. 0 shows the entire list, regardless of the manga follow type.
- `hentai_mode`: The [hentai mode](https://github.com/Proxymiity/MangaDex.py/wiki/Types#Hentai-Mode) used to filter results.

***

<a name="MangaDex.get_user_updates"></a>
##### `get_user_updates(id_: int = 0, follow_type: int = 0, hentai_mode: int = 1, delayed=False, include_blocked=False)`
_Gets an user's manga feed with the specified ID.  
Note: Permissions are enforced when using this call._  
**You must be logged in to use this call.**  

Returns: Array[[`UserUpdate`](https://github.com/Proxymiity/MangaDex.py/wiki/User#UserUpdate), ...]  
Raises: [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError)  
Arguments:
- `id_`: The ID of the User. Use `0` to select the User currently logged in.
- `follow_type`: The [type of follow](https://github.com/Proxymiity/MangaDex.py/wiki/Types#Follow-Type) to get. 0 shows the entire list, regardless of the manga follow type.
- `hentai_mode`: The [hentai mode](https://github.com/Proxymiity/MangaDex.py/wiki/Types#Hentai-Mode) used to filter results.
- `delayed`: Include delayed chapters.
- `include_blocked`: Include groups blocked by user.

***

<a name="MangaDex.get_user_ratings"></a>
##### `get_user_ratings(id_: int = 0)`
_Gets an user's ratings with the specified ID.  
Note: Permissions are enforced when using this call._  
**You must be logged in to use this call.**  

Returns: Dict{manga_id: rating, ...}  
Raises: [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError)  
Arguments:
- `id_`: The ID of the User. Use `0` to select the User currently logged in.

***

<a name="MangaDex.get_user_"></a>
##### `get_user_manga(id_: int, uid: int = 0)`
_Gets an user's manga from their list._  
**You must be logged in to use this call.**  

Returns: [`UserFollow`](https://github.com/Proxymiity/MangaDex.py/wiki/User#UserFollow)  
Raises: [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError)  
Arguments:
- `id_`: The ID of the Manga.
- `uid`: The ID of the User. Use `0` to select the User currently logged in.

***

<a name="MangaDex.set_user_markers"></a>
##### `set_user_markers(mangas: list, read: bool, _id: int = 0)`
_Sets chapters read or unread. The user must have the manga in its MDList._  
**You must be logged in to use this call.**  

Returns: `True` if successful.  
Raises: [`APIError`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#APIError)  
Arguments:
- `mangas`: A list with the IDs of the mangas you want to set.
- `read`: True means set mangas as read, False means set them as unread.
- `id_`: The ID of the User. Use `0` to select the User currently logged in.

***

<a name="APIError"></a>
### `MangaDexPy.APIError`
Represents an API Error.

Yields:
<a name="APIError.code"></a>
- `code` int  
  The HTTP code returned by the request made to the API.
<a name="APIError.data"></a>
- `data` Dict{"code": int, "status": str, "message": str}  
  The JSON data of what happened, if not a `5xx` error.