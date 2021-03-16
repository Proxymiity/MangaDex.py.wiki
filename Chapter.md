<a name="Chapter"></a>
### `MangaDexPy.Chapter`
_Represents a MangaDex Chapter._  

Yields:
<a name="Chapter.id"></a>
- `id` int  
  The ID of the Chapter.
<a name="Chapter.hash"></a>
- `hash` str  
  The hash of the Chapter.
<a name="Chapter.manga_id"></a>
- `manga_id` int  
  The ID of the associated Manga.
<a name="Chapter.manga_title"></a>
- `manga_title` str  
  The title of the associated Manga.
<a name="Chapter.volume"></a>
- `volume` str  
  The volume this Chapter is in.
<a name="Chapter.chapter"></a>
- `chapter` str  
  The chapter this Chapter represents.
<a name="Chapter.title"></a>
- `title` str  
  The title of this Chapter.
<a name="Chapter.language"></a>
- `language` str  
  The language of this Chapter.
<a name="Chapter.groups"></a>
- `groups` Array[[`PartialGroup`](https://github.com/Proxymiity/MangaDex.py/wiki/Partial#PartialGroup), ...]  
  The group/Groups that published this chapter.
<a name="Chapter.uploader"></a>
- `uploader` int  
  The uploader of this Chapter.
<a name="Chapter.timestamp"></a>
- `timestamp` int  
  The timestamp this chapter has been uploaded at.
<a name="Chapter.thread_id"></a>
- `thread_id` int  
  The ID of the thread associated with this Chapter.
<a name="Chapter.views"></a>
- `views` int  
  The number of views for this Chapter.
<a name="Chapter.pages"></a>
- `pages` Array[str, ...]  
  The pages names used by MD@H clients.
  _[more info](https://github.com/Proxymiity/MangaDex.py/wiki/Servers)_
<a name="Chapter.server"></a>
- `server` str  
  The URL of the primary MD@H client.
  _[more info](https://github.com/Proxymiity/MangaDex.py/wiki/Servers)_
<a name="Chapter.fallback_server"></a>
- `fallback_server` str  
  The URL of the fallback MD@H client.
  _[more info](https://github.com/Proxymiity/MangaDex.py/wiki/Servers)_
<a name="Chapter.server_status"></a>
- `server_status` str  
  The status of the MD@H network.
  _[more info](https://github.com/Proxymiity/MangaDex.py/wiki/Servers)_

Calls:
<a name="Chapter.get_page"></a>
- `get_page(page, fallback=False)`  
  _Formats an URL pointing to an image._  
  Returns: `str` containing the page URL  
  Arguments:
    - `page`: The requested page. 0 means the first, -1 the latest, and so on.
    - `fallback`: Whether or not to use the [fallback server](https://github.com/Proxymiity/MangaDex.py/wiki/Chapter#Chapter.fallback_server)

<a name="Chapter.format_url"></a>
- `format_url(img, fallback=False)`  
  _Formats an URL pointing to an image._  
  Returns: `str` containing the page URL  
  Arguments:
    - `img`: The page's file name. _Filenames are available in the [`pages`](https://github.com/Proxymiity/MangaDex.py/wiki/Chapter#Chapter.pages) array_
    - `fallback`: Whether or not to use the [fallback server](https://github.com/Proxymiity/MangaDex.py/wiki/Chapter#Chapter.fallback_server)

<a name="Chapter.refresh"></a>
- `refresh()`  
  _Attempts to get a new server, fallback server and status._
  Returns: `nothing`  
