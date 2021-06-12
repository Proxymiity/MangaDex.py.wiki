<a name="Chapter"></a>
### `MangaDexPy.Chapter`
_Represents a MangaDex Chapter._  

Yields:
<a name="Chapter.id"></a>
- `id` str  
  The UUID of the Chapter.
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
<a name="Chapter.hash"></a>
- `hash` str  
  The hash of the Chapter.
<a name="Chapter.pages"></a>
- `pages` Array[str, ...]  
  Page files used by MD@H clients.
  _[more info](https://github.com/Proxymiity/MangaDex.py/wiki/Servers)_
<a name="Chapter.pages_redux"></a>
- `pages_redux` Array[str, ...]  
  Low-quality page files used by MD@H clients.
  _[more info](https://github.com/Proxymiity/MangaDex.py/wiki/Servers)_
<a name="Chapter.published_at"></a>
- `published_at` str:datetime `YYYY-MM-DDTHH:MM:SS+00:00`  
  The datetime this Chapter has been published at.
<a name="Chapter.created_at"></a>
- `created_at` str:datetime `YYYY-MM-DDTHH:MM:SS+00:00`  
  The datetime this Chapter has been created at.
<a name="Chapter.updated_at"></a>
- `updated_at` str:datetime `YYYY-MM-DDTHH:MM:SS+00:00`  
  The datetime this Chapter has been updated at.
<a name="Chapter.parent_manga"></a>
- `parent_manga` str|[`Manga`](https://github.com/Proxymiity/MangaDex.py/wiki/Manga#Manga)  
  The UUID of the parent Manga.
  Will return a Manga object if the previous api call included 'manga'
<a name="Chapter.group"></a>
- `group` Array[str, ...]|Array[[`Group`](https://github.com/Proxymiity/MangaDex.py/wiki/Group#Group)]  
  UUID of groups that published this Chapter.
  Will return an array of Group objects if the previous call included 'scanlation_group'
<a name="Chapter.uploader"></a>
- `uploader` str|[`User`](https://github.com/Proxymiity/MangaDex.py/wiki/User#User)  
  UUID of the user that uploaded this Chapter.
  Will return an User object if the previous api call included 'user'

Calls:
<a name="Chapter.get_md_network"></a>
- `get_md_network(force_443=False)`  
  _Gets a Network node to view/download this Chapter._  
  Returns: [`NetworkChapter`](https://github.com/Proxymiity/MangaDex.py/wiki/Network#NetworkChapter)   
  Arguments:
    - `force_443`: Whether or not to use a server that exposes the standard HTTPS port. (This isn't needed unless you're in a controlled network environment)
