<a name="Manga"></a>
### `MangaDexPy.Manga`
_Represents a MangaDex Manga._  

Yields:
<a name="Manga.id"></a>
- `id` int  
  The ID of the Manga.
<a name="Manga.title"></a>
- `title` str  
  The title of the Manga.
<a name="Manga.titles"></a>
- `titles` str  
  Alternate names for the Manga.
<a name="Manga.desc"></a>
- `desc` str  
  The Manga's description (the plot/synopsis).
<a name="Manga.artist"></a>
- `artist` Array[str, ...]  
  A list of artists for this Manga.
<a name="Manga.author"></a>
- `author` Array[str, ...]  
  A list of authors for this Manga.
<a name="Manga.language"></a>
- `language` str  
  The language code for this Manga.
<a name="Manga.status"></a>
- `status` str/None  
  The current publication status for this Manga (ongoing/completed).
<a name="Manga.type"></a>
- `type` str/None  
  The "demographic state" for this Manga (Shounen/Seinen/Josei/Shoujo).
<a name="Manga.tag_ids"></a>
- `tag_ids` Array[int, ...]  
  Returns a list of integers. See [`.get_tags()`](https://github.com/Proxymiity/MangaDex.py/wiki/Manga#Manga.get_tags) to retrieve tag names for this Manga.
<a name="Manga.last_chapter"></a>
- `last_chapter` str  
  The last chapter number currently out for this Manga.
<a name="Manga.last_volume"></a>
- `last_volume` str  
  The last volume number currently out for this Manga.
<a name="Manga.hentai"></a>
- `hentai` bool  
  Whether or not this manga is tagged as hentai.
<a name="Manga.links"></a>
- `links` Dict{"name": "id", ...}  
  A dictionary with references towards external services such as MyAnimeList, Kitsu, etc.
<a name="Manga.relations"></a>
- `relations` Array[[`Relation`](https://github.com/Proxymiity/MangaDex.py/wiki/Relation#Relation), ...]  
  A list with [`Relations`](https://github.com/Proxymiity/MangaDex.py/wiki/Relation#Relation) between the Manga and other mangas (shared universe, sequel, etc).
<a name="Manga.ratings"></a>
- `ratings` Dict{"bayesian": float, "mean": float, "users": float}  
  A dictionary with 3 rating types.
<a name="Manga.views"></a>
- `views` int  
  The number of views for this Manga.
<a name="Manga.follows"></a>
- `follows` int  
  The number of follows for this Manga.
<a name="Manga.comments"></a>
- `comments` int  
  The number of comments for this Manga.
<a name="Manga.last_upload"></a>
- `last_upload`   
  The latest upload's timestamp for this Manga.
<a name="Manga.cover"></a>
- `cover` str  
  An URL referring to the main cover for this Manga.
<a name="Manga.chapters"></a>
- `chapters` Array[[`PartialChapter`](https://github.com/Proxymiity/MangaDex.py/wiki/Partial#PartialChapter), ...]  
  Returns the list of chapters that are associated with this Manga.
  _This is only populated when the manga is retrieved with `full=True`._
<a name="Manga.groups"></a>
- `groups` Array[[`PartialGroup`](https://github.com/Proxymiity/MangaDex.py/wiki/Partial#PartialGroup), ...]  
  Returns the list of groups that have uploaded to this Manga.
  _This is only populated when the manga is retrieved with `full=True`._

Calls:
<a name="Manga.get_tags"></a>
- `get_tags()`  
  _Retrieves the Manga's tags_  
  Returns: Array[[`MangaTag`](https://github.com/Proxymiity/MangaDex.py/wiki/Manga#MangaTag), ...] containing the page URL

<a name="Manga.get_covers"></a>
- `get_covers()`  
  _Retrieves the Manga's covers_  
  Returns: `DictArray[{"volume": int, "url": str}, ...]` containing the cover volume and URL

***

<a name="MangaTag"></a>
### `MangaDexPy.MangaTag`
_Represents a MangaDex Manga Tag. This can be retrieved using [`Manga.get_tags()`](https://github.com/Proxymiity/MangaDex.py/wiki/Manga#Manga.get_tags)_  

Yields:
<a name="MangaTag.id"></a>
- `id` int  
  The ID of the Tag.
<a name="MangaTag.name"></a>
- `name` str  
  The name of the Tag.
<a name="MangaTag.type"></a>
- `type` str  
  The type of Tag. Can be `Format`, `Genre`, `Theme` or `Content`.
<a name="MangaTag.desc"></a>
- `desc` str  
  This Tag's description. Can be null if the API doesn't have a description for this Tag.