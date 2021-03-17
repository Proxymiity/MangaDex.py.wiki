<a name="Follow-Type"></a>
### Follow Type
- `0`: The Manga isn't followed by the User.
- `1`: Reading
- `2`: Completed
- `3`: On hold
- `4`: Plan to read
- `5`: Dropped
- `6`: Re-reading

***

<a name="Hentai-Mode"></a>
### Hentai Modes
- `disabled`: No hentai titles witll be shown. (Mode `0`)
- `show`: Both normal and hentai titles will be shown. (Mode `1`)
- `only`: Only hentai titles will be shown. (Mode `2`)

**Beware: thees strings are only returned with the [`get_user_settings()`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#MangaDex.get_user_settings) call, in the [`UserSettings`](https://github.com/Proxymiity/MangaDex.py/wiki/User#UserSettings) class.**  
In the [`get_user_list()`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#MangaDex.get_user_list) call, the hentai mode is an integer.

***

<a name="Relation-Type"></a>
### Relation Types
A relation type puts a name on a link between two Mangas. Here's how MangaDex classifies Manga relations:
- `prequel`: A story that precedes that Manga. `sequel`: A story that follows that Manga.
- `adaptation`: That Manga is adapted from another story. `spin_off`: A story adapted from this Manga.
- `side_story`: This is not the main storyline. (This Manga should be the main) - `main`: This is the main storyline. (This Manga shouldn't be the main)
- `alternate`: An alternate story/version of that Manga.
- `doujinshi`: A R18 story/version of that Manga. `based`: A SFW story/version of that Manga.
- `colored`: This is a colored version of that Manga. `monochrome`: This is a "black and white" version of that Manga.
- `shared_universe`: This Manga shares the same universe.
- `same_franchise`: This Manga has the same franchise.
- `pre_serialization`: A pre serialization of that Manga. `serialization`: A serialization of that Manga.

*Manga, here, refers to the object the Relation is inherited from.  
Please think in your head: "This Manga has a [Relation.type](https://github.com/Proxymiity/MangaDex.py/wiki/Relation#Relation.type). The name of that Relation.type is [Relation.name](https://github.com/Proxymiity/MangaDex.py/wiki/Relation#Relation.name)"  
e.g. "Fate/kaleid liner PRISMA☆ILLYA has a sequel. The name of that sequel is Fate/kaleid liner PRISMA☆ILLYA 2wei!"*

***

<a name="User-Rank"></a>
### User Ranks
User ranks are returned in [`User.level_id`](https://github.com/Proxymiity/MangaDex.py/wiki/User#User.level_id).  
*level_ids aren't documented anywhere. This will be updated based on what I find using the API.*
- `0`: Banned from the website
- `3`: User
- `5`: Group Leader
- `6`: Power Uploader (uploaded more than 500 chapters)
- `9`: VIP
- `12`: Moderator
- `15`: Developer
- `16`: Administrator