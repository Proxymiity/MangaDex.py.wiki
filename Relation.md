<a name="Relation"></a>
### `MangaDexPy.Relation`
_Represents a Relation between two Mangas._  

Yields:
<a name="Relation.id"></a>
- `id` int  
  The ID of the related Manga.
<a name="Relation.title"></a>
- `title` str  
  The name of the related Manga.
<a name="Relation.type"></a>
- `type` str  
  The type of relation the targeted Manga has with the parent Manga class of this Relation.
<a name="Relation.hentai"></a>
- `hentai` bool  
  Whether or not the targeted Manga is a hentai.

### Relation types
`prequel`, `sequel`, `adaptation`, `spin_off`, `side_story`, `main`, `alternate`, `doujinshi`, `based`, `colored`, `monochrome`, `shared_universe`, `same_franchise`, `pre_serialization`, `serialization`
