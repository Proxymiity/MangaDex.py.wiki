<a name="NetworkChapter"></a>
### `MangaDexPy.NetworkChapter`
_Represents a MangaDex Chapter pulled from the MD@H Network. [more info](https://github.com/Proxymiity/MangaDex.py/wiki/Servers)_  

Yields:
<a name="NetworkChapter.valid_thru"></a>
- `valid_thru` int  
  The timestamp at which links in this NetworkChapter will be expired. (Depends on clients.)
<a name="NetworkChapter.parent_chapter"></a>
- `parent_chapter` Chapter  
  The Chapter behind this NetworkChapter.
<a name="NetworkChapter.node_url"></a>
- `node_url` str  
  The base URL for this server.
<a name="NetworkChapter.pages"></a>
- `pages` Array[str, ...]  
  Page URLs.
  _[more info](https://github.com/Proxymiity/MangaDex.py/wiki/Servers)_
<a name="NetworkChapter.pages_redux"></a>
- `pages_redux` Array[str, ...]  
  Low-quality page URLs.
  _[more info](https://github.com/Proxymiity/MangaDex.py/wiki/Servers)_

Calls:
<a name="NetworkChapter.report"></a>
- `report(url: str, success: bool, cache_header: bool, req_bytes: int, req_duration: int)`  
  _Reports statistics for a chapter pulled from the MD@H Network. [more info](https://github.com/Proxymiity/MangaDex.py/wiki/Servers)_  
  This is a direct call to [`MangaDex.network_report`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#MangaDex.network_report)
