<a name="Manga"></a>
### `MangaDexPy.Manga`
_Represents a MangaDex Manga._  

Yields:
<a name="Manga.id"></a>
- `id` str  
  The UUID of the Manga.
<a name="Manga.title"></a>
- `title` Dict{"en":str, ...}  
  The title of the Manga.
<a name="Manga.titles"></a>
- `titles` DictArray[{"en":str, ...}]  
  Alternate names for the Manga.
<a name="Manga.desc"></a>
- `desc` Dict{"en":str, ...}  
  The Manga's description (the plot/synopsis).
<a name="Manga.locked"></a>
- `locked` bool  
  Manga is locked by MangaDex staff.
<a name="Manga.links"></a>
- `links` Dict{"[reference](https://api.mangadex.org/docs.html#section/Static-data/Manga-links-data)": str, ...}  
  A dictionary with references towards external services such as MyAnimeList, Kitsu, etc.
<a name="Manga.language"></a>
- `language` str  
  The language code for this Manga.
<a name="Manga.last_volume"></a>
- `last_volume` str  
  The last volume number currently out for this Manga.
<a name="Manga.last_chapter"></a>
- `last_chapter` str  
  The last chapter number currently out for this Manga.
<a name="Manga.type"></a>
- `type` str/None  
  The [demographic](https://api.mangadex.org/docs.html#section/Static-data/Manga-publication-demographic) for this Manga.
<a name="Manga.status"></a>
- `status` str  
  The current publication [status](https://api.mangadex.org/docs.html#section/Static-data/Manga-reading-status) for this Manga.
<a name="Manga.year"></a>
- `year` int  
  The year of publication for this Manga.
<a name="Manga.content"></a>
- `content` str  
  The [content](https://api.mangadex.org/docs.html#section/Static-data/Manga-content-rating) type for this Manga.
<a name="Manga.tags"></a>
- `tags` Array[[`MangaTag`](https://github.com/Proxymiity/MangaDex.py/wiki/Manga#MangaTag), ...]  
  Tags associated with this Manga.
<a name="Manga.created_at"></a>
- `created_at` str:datetime `YYYY-MM-DDTHH:MM:SS+00:00`  
  The datetime this Manga has been created at.
<a name="Manga.updated_at"></a>
- `updated_at` str:datetime `YYYY-MM-DDTHH:MM:SS+00:00`  
  The datetime this Manga has been updated at.
<a name="Manga.author"></a>
- `author` Array[str, ...]|Array[[`Author`](https://github.com/Proxymiity/MangaDex.py/wiki/Author#Author)]  
  A list of UUIDs of Authors for this Manga.
  Will return an array of Author objects if the previous call included 'author'
<a name="Manga.artist"></a>
- `artist` Array[str, ...]|Array[[`Author`](https://github.com/Proxymiity/MangaDex.py/wiki/Author#Author)]  
  A list of UUIDs of Artists for this Manga.
  Will return an array of Author objects if the previous call included 'artist'
<a name="Manga.cover"></a>
- `cover` str|[`Cover`](https://github.com/Proxymiity/MangaDex.py/wiki/Cover#Cover)  
  The UUID of the latest cover for this Manga.
  Will return a Cover object if the previous call included 'cover_art'

Calls:
<a name="Manga.get_chapters"></a>
- `get_chapters()`  
  _Retrieves the Manga's chapters_  
  Returns: Array[[`Chapter`](https://github.com/Proxymiity/MangaDex.py/wiki/Chapter#Chapter), ...]

<a name="Manga.get_covers"></a>
- `get_covers()`  
  _Retrieves the Manga's covers_  
  Returns: Array[[`Cover`](https://github.com/Proxymiity/MangaDex.py/wiki/Cover#Cover), ...]

***

<a name="MangaTag"></a>
### `MangaDexPy.MangaTag`
_Represents a MangaDex Manga Tag._  

Yields:
<a name="MangaTag.id"></a>
- `id` int  
  The UUID of the Tag.
<a name="MangaTag.name"></a>
- `name` str  
  The name of the Tag.
