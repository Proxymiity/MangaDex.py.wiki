<a name="Group"></a>
### `MangaDexPy.Group`
_Represents a MangaDex Group._  

Yields:
<a name="Group.id"></a>
- `id` int  
  The ID of the Group.
<a name="Group.name"></a>
- `name` str  
  The name of the Group.
<a name="Group.names"></a>
- `names` Array[str, ...]  
  Alternate names for the Group.
<a name="Group.language"></a>
- `language` str  
  The group's language.
<a name="Group.leader"></a>
- `leader` [`PartialUser`](https://github.com/Proxymiity/MangaDex.py/wiki/Partial#PartialUser)  
  The group's leader.
<a name="Group.members"></a>
- `members` Array[[`PartialUser`](https://github.com/Proxymiity/MangaDex.py/wiki/Partial#PartialUser), ...]  
  Group members.
<a name="Group.desc"></a>
- `desc` str  
  The Group's description.
<a name="Group.website"></a>
- `website` str  
  The Group's website.
<a name="Group.discord"></a>
- `discord` str  
  The Group's discord server link.
<a name="Group.irc_server"></a>
- `irc_server` str  
  The Group's IRC server.
<a name="Group.irc_channel"></a>
- `irc_channel` str  
  The Group's IRC channel.
<a name="Group.email"></a>
- `email` str  
  The public email of the Group.
<a name="Group.founded_on"></a>
- `founded_on` str  
  The Group creation date, in `yyyy-mm-dd`.
<a name="Group.follows"></a>
- `follows` int  
  The number of followers.
<a name="Group.views"></a>
- `views` int  
  The number of views for the Group's page.
<a name="Group.chapters"></a>
- `chapters` int  
  The number of chapters uploaded by the Group.
<a name="Group.thread_id"></a>
- `thread_id` int  
  The Group's thread ID.
<a name="Group.thread_posts"></a>
- `thread_posts` int  
  The Group's thread posts.
<a name="Group.locked"></a>
- `locked` bool  
  Indicates if the Group is locked (cannot upload chapter if member).
<a name="Group.inactive"></a>
- `inactive` bool  
  Indicates if the Group is marked as inactive.
<a name="Group.delay"></a>
- `delay` int  
  Indicates the Group's upload delay.
<a name="Group.last_update"></a>
- `last_update` int  
  Indicates the last update's timestamp.
<a name="Group.banner"></a>
- `banner` str  
  Returns the group's banner URL.
<a name="Group.chapters_uploaded"></a>
- `chapters_uploaded` (Array[[`PartialChapter`](https://github.com/Proxymiity/MangaDex.py/wiki/Partial#PartialChapter), ...])  
  Returns a list of [`PartialChapter`](https://github.com/Proxymiity/MangaDex.py/wiki/Partial#PartialChapter) with every chapter uploaded by this Group.
  _This is only populated when the group is retrieved with `full=True`._
<a name="Group.collabs"></a>
- `collabs` (Array[[`PartialGroup`](https://github.com/Proxymiity/MangaDex.py/wiki/Partial#PartialGroup), ...])  
  Returns a list of [`PartialGroup`](https://github.com/Proxymiity/MangaDex.py/wiki/Partial#PartialGroup) with every group this Group has shared chapters with.
  _This is only populated when the group is retrieved with `full=True`._
