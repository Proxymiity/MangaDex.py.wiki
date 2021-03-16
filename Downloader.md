<a name="downloader.dl_page"></a>
##### `dl_page(chapter: MangaDexPy.Chapter, page, path, fallback=False)`
_Downloads a page from MangaDex._  
Returns: Nothing  
Arguments:
- `chapter`: The Chapter to download
- `page`: The page name (not number!)
- `path`: The path to the directory where you want the page to be downloaded
- `fallback`: Whether or not to use a fallback server

***

<a name="downloader.dl_chapter"></a>
##### `dl_chapter(chapter: MangaDexPy.Chapter, path, time_controller=1, fallback=False)`
_Downloads an entire chapter from MangaDex._  
Returns: Nothing  
Arguments:
- `chapter`: The Chapter to download
- `path`: The path to the directory where you want pages to be downloaded
- `time_controller`: How much seconds to wait between each page (MangaDex [being hosted by multiple users across hundreds of nodes](https://github.com/Proxymiity/MangaDex.py/wiki/Servers), please refrain from putting it to 0).
- `fallback`: Whether or not to use a fallback server

***

### Example
````
>>> import MangaDexPy
>>> from MangaDexPy import downloader
>>> chapter = cli.get_chapter(cli.get_manga(24724, full=True).chapters[0].id)
>>> downloader.dl_chapter(chapter, "C:\\Users\\Proxy\\Downloads\\Manga") #You need to escape backslashes in python.
````
If you want to print progress info or whatever, I strongly advise you to override this function by copying it in your code.  
To download low quality chapters, see [`get_chapter()`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#MangaDex.get_chapter).