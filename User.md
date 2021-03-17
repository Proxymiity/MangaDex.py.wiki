<a name="User"></a>
### `MangaDexPy.User`
_Represents a MangaDex User._  

Yields:
<a name="User.id"></a>
- `id` int  
  The ID of the User.
<a name="User.username"></a>
- `username` str  
  The username of the User.
<a name="User.level_id"></a>
- `level_id` int  
  [The rank of the User.](https://github.com/Proxymiity/MangaDex.py/wiki/Types#User-Rank)
<a name="User.joined"></a>
- `joined` int  
  The timestamp the User joined MangaDex at.
<a name="User.last_seen"></a>
- `last_seen` int  
  The timestamp the User was last seen at.
<a name="User.website"></a>
- `website` str  
  The User's website.
<a name="User.bio"></a>
- `bio` str  
  The User's bio.
<a name="User.views"></a>
- `views` int  
  The User's profile view count.
<a name="User.uploads"></a>
- `uploads` int  
  The number of chapters this User uploaded.
<a name="User.premium"></a>
- `premium` bool  
  True if the User donated to MangaDex. Else, False.
<a name="User.md_ah"></a>
- `md_ah` int  
  Different from zero if the User has a [MD@H client](https://github.com/Proxymiity/MangaDex.py/wiki/Servers).
<a name="User.avatar"></a>
- `avatar` str  
  A direct URL to the User's avatar.
<a name="User.chapters_uploaded"></a>
- `chapters_uploaded` Array[[`PartialChapter`](https://github.com/Proxymiity/MangaDex.py/wiki/Partial#PartialChapter), ...]  
  A list with every chapter the User uploaded.
  _This is only populated when the user is retrieved with `full=True`._
<a name="User.groups"></a>
- `groups` Array[[`PartialGroup`](https://github.com/Proxymiity/MangaDex.py/wiki/Partial#PartialGroup), ...]  
  A list with every group this User uploaded to. This does not mean that the user is in one of this groups.
  _This is only populated when the user is retrieved with `full=True`._

***

<a name="UserSettings"></a>
### `MangaDexPy.UserSettings`
_Represents a MangaDex User's settings._  

Yields:
<a name="UserSettings.id"></a>
- `id` int  
  The ID of the MangaDex User.
<a name="UserSettings.hentai_mode"></a>
- `hentai_mode` str  
  The User's current hentai mode (disabled/show/only).
<a name="UserSettings.latest_update"></a>
- `latest_update` int  
  The latest update of this User's Settings.
  _Please note that this value may not work properly._
<a name="UserSettings.show_moderated_posts"></a>
- `show_moderated_posts` bool  
  Whether or not to show posts that have been deleted by a moderator.
<a name="UserSettings.show_unavailable_chapters"></a>
- `show_unavailable_chapters` bool  
  Whether or not to show unreadable chapters, this includes chapters that are in the approval queue.
<a name="UserSettings.whitelisted_languages"></a>
- `whitelisted_languages` DictArray[{"id": "lang"}, ...]  
  If the only item is not `{"id": ""}`, then the results are filtered, and this property lists the viewable languages.
<a name="UserSettings.blacklisted_tags"></a>
- `blacklisted_tags` DictArray[{"id": int}]  
  If the only item is not `{"id": 0}`, then some tags will not show in the viewable mangas.

***

<a name="UserFollow"></a>
### `MangaDexPy.UserFollow`
_Represents a MangaDex User's followed manga. (Or, a manga followed by a MangaDex User, whatever.)_  

Yields:
<a name="UserFollow.user"></a>
- `user` int  
  The ID of the User reading this manga.
<a name="UserFollow.id"></a>
- `id` int  
  The manga's ID.
<a name="UserFollow.title"></a>
- `title` str  
  The manga's title.
<a name="UserFollow.hentai"></a>
- `hentai` bool  
  Whether this manga is tagged as hentai.
<a name="UserFollow.follow_type"></a>
- `follow_type` int  
  The [type of follow](https://github.com/Proxymiity/MangaDex.py/wiki/Types#Follow-Type) used by this manga.
<a name="UserFollow.user_volume"></a>
- `user_volume` str  
  Returns the User's volume progression (what volume the user stopped reading at).
<a name="UserFollow.user_chapter"></a>
- `user_chapter` str  
  Returns the User's chapter progression (what chapter the user stopped reading at).
<a name="UserFollow.user_rating"></a>
- `user_rating` int  
  On a scale of 0 to 10, represents the rating of the User.
<a name="UserFollow.cover"></a>
- `cover` str  
  An URL referring to the main cover for this manga.

***

<a name="UserUpdate"></a>
### `MangaDexPy.UserUpdate`
_Represents a MangaDex User's manga update. (Or, an update followed by a MangaDex User, whatever.)_  

Yields:
<a name="UserUpdate.id"></a>
- `id` int  
  The ID of the chapter that has been updated (uploaded).
<a name="UserUpdate.hash"></a>
- `hash` str  
  The hash of the chapter.
<a name="UserUpdate.manga_id"></a>
- `manga_id` int  
  The ID of the associated manga.
<a name="UserUpdate.manga_title"></a>
- `manga_title` str  
  The title of the associated manga.
<a name="UserUpdate.volume"></a>
- `volume` str  
  The volume this chapter is in.
<a name="UserUpdate.chapter"></a>
- `chapter` str  
  The chapter this chapter represents.
<a name="UserUpdate.title"></a>
- `title` str  
  The title of this chapter.
<a name="UserUpdate.language"></a>
- `language` str  
  The language of this chapter.
<a name="UserUpdate.groups"></a>
- `groups` Array[int, ...]  
  The group/Groups that published this chapter.
<a name="UserUpdate.uploader"></a>
- `uploader` int  
  The uploader of this chapter.
<a name="UserUpdate.timestamp"></a>
- `timestamp` int  
  The timestamp this chapter has been uploaded at.
<a name="UserUpdate.thread_id"></a>
- `thread_id` int  
  The ID of the thread associated with this chapter.
<a name="UserUpdate.comments"></a>
- `views` int  
  The number of views for this chapter.
<a name="UserUpdate.views"></a>
- `views` int  
  The number of views for this chapter.
<a name="UserUpdate.read"></a>
- `views` bool  
  Whether or not this manga has been read by the User.
