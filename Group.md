<a name="Group"></a>
### `MangaDexPy.Group`
_Represents a MangaDex Group._  

Yields:
<a name="Group.id"></a>
- `id` str  
  The UUID of the Group.
<a name="Group.name"></a>
- `name` str  
  The name of the Group.
<a name="Group.desc"></a>
- `desc` str  
  The description of the Group.
<a name="Group.website"></a>
- `website` str  
  The website of the Group.
<a name="Group.irc_server"></a>
- `irc_server` str  
  The IRC Server of the Group.
<a name="Group.irc_channel"></a>
- `irc_channel` str  
  The IRC Channel of the Group.
<a name="Group.discord"></a>
- `discord` str  
  The Discord server of the Group.
<a name="Group.email"></a>
- `email` str  
  The mail address of the Group.
<a name="Group.locked"></a>
- `locked` bool  
  Whether or not the Group is locked.
<a name="Group.official"></a>
- `official` bool  
  Whether or not the Group is an official group.
<a name="Group.verified"></a>
- `verified` bool  
  Whether or not the Group is verified.
<a name="Group.leader"></a>
- `leader` [`User`](https://github.com/Proxymiity/MangaDex.py/wiki/User#User)  
  The Group's leader.
<a name="Group.members"></a>
- `members` Array[[`User`](https://github.com/Proxymiity/MangaDex.py/wiki/User#User), ...]  
  Group members.
<a name="Group.created_at"></a>
- `created_at` str:datetime `YYYY-MM-DDTHH:MM:SS+00:00`  
  The datetime this Group has been created at.
<a name="Group.updated_at"></a>
- `updated_at` str:datetime `YYYY-MM-DDTHH:MM:SS+00:00`  
  The datetime this Group has been updated at.
