<a name="PartialChapter"></a>
### `MangaDexPy.PartialChapter`
_Represents a Partial MangaDex Chapter. (This is a chapter, without the pages/server info.)_  

Yields:
<a name="PartialChapter.id"></a>
- `id` int  
  The ID of the Chapter.
<a name="PartialChapter.hash"></a>
- `hash` str  
  The hash of the Chapter.
<a name="PartialChapter.manga_id"></a>
- `manga_id` int  
  The ID of the associated Manga.
<a name="PartialChapter.manga_title"></a>
- `manga_title` str  
  The title of the associated Manga.
<a name="PartialChapter.volume"></a>
- `volume` str  
  The volume this Chapter is in.
<a name="PartialChapter.chapter"></a>
- `chapter` str  
  The chapter this Chapter represents.
<a name="PartialChapter.title"></a>
- `title` str  
  The title of this Chapter.
<a name="PartialChapter.language"></a>
- `language` str  
  The language of this Chapter.
<a name="PartialChapter.groups"></a>
- `groups` Array[[`PartialGroup`](https://github.com/Proxymiity/MangaDex.py/wiki/Partial#PartialGroup), ...]  
  The group/Groups that published this chapter.
<a name="PartialChapter.uploader"></a>
- `uploader` int  
  The uploader of this chapter.
<a name="PartialChapter.timestamp"></a>
- `timestamp` int  
  The timestamp this chapter has been uploaded at.
<a name="PartialChapter.thread_id"></a>
- `thread_id` int  
  The ID of the thread associated with this chapter.
<a name="PartialChapter.views"></a>
- `views` int  
  The number of views for this chapter.

***

<a name="PartialGroup"></a>
### `MangaDexPy.PartialGroup`
_Represents a Partial MangaDex Group. (This is a group, but only with the id/name in it.)_  

Yields:
<a name="PartialGroup.id"></a>
- `id` int  
  The ID of the Group.
<a name="PartialGroup.name"></a>
- `name` str  
  The name of the Group.

***

<a name="PartialUser"></a>
### `MangaDexPy.PartialUser`
_Represents a Partial MangaDex User. (This is an user, but only with the id/username in it.)_  

Yields:
<a name="PartialUser.id"></a>
- `id` int  
  The ID of the User.
<a name="PartialUser.name"></a>
- `username` str  
  The name of the User.