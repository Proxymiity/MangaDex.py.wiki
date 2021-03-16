# What is MD@H?
MD@H, mdah or simply MangaDex@Home, is a user-hosted, cache server for MangaDex.  
The network is made of volunteers that runs their own servers or computers, for the sake of the Horny Jail.  
"Basically, your machine will act as a server where a tiny portion of older MangaDex chapters will be stored and when a reader wants to read an older chapter, it will be "fetched" from your machine and served to the reader." ([more info on MD's mdah page](https://mangadex.org/md_at_home/))

# How to download from MD@H?
So, basically, if you want to download from MangaDex, you'll have to use the API to fetch images.
A [Chapter](https://github.com/Proxymiity/MangaDex.py/wiki/Chapter) has a set of [pages](https://github.com/Proxymiity/MangaDex.py/wiki/Chapter#Chapter.pages). 
You can retrieve the list of pages by calling the [`get_chapter()`](https://github.com/Proxymiity/MangaDex.py/wiki/MangaDex#MangaDex.get_chapter) function with a chapter ID:
````python
>>> import MangaDexPy
>>> cli = MangaDexPy.MangaDex()
>>> chapter = cli.get_chapter(cli.get_manga(24724, full=True).chapters[0].id)
>>> chapter.pages
['1-3a604117709612f29d1a2d21612822f676bcb38a4f378e73fec2c7f1298afac4.jpg',
'2-619df12bbb7eeab3eea0f351e303279cad6aac8aaf07289adec678a571262bff.jpg',
...,
'26-f50267e479b81cfa6d0622400e49dceaafd085703d063ee069e61f1db44f309c.jpg',
'27-5971dd9f63218c00260c5f5e95adcdd3dff002f7f1278216345197a392223854.jpg']
````
These are the page filenames as they are stored on MD@H clients. To retrieve a page from a client, you'll need to be authenticated with a token, which is included in [`Chapter.server`](https://github.com/Proxymiity/MangaDex.py/wiki/Chapter#Chapter.server). You can build a link with [`Chapter.get_page()`](https://github.com/Proxymiity/MangaDex.py/wiki/Chapter#Chapter.get_page) using the page index (0 being the first page, -1 the last, etc.) or with [`Chapter.format_url()`](https://github.com/Proxymiity/MangaDex.py/wiki/Chapter#Chapter.format_url) using the page name.
````
>>> chapter.get_page(0)
'https://agrfaez4v18ee.rmhkd98sb0x3y.mangadex.network:443/Pgx5XF_-KmSobNizAJay9CRTHUaK3nH2VPnM4gFCu7mtib8YThA7EkGlfSTquIFsVGMemzXSTL5lNY4B5sLWClLakIt9qPKJhXD6l8tcUGR30u0TB7YxcdxWvIEMMxCz00g3gGgzxjKdfZAoPJQzz6a4QvygcRR7Rs7X46vNa0J4a8D00081dQPF-WF5Aezd7XejgvRs67x950jcGNl0rnphp8Mmcg/data/7d68dbe3f684dc4c1a68d98179037aa6/1-3a604117709612f29d1a2d21612822f676bcb38a4f378e73fec2c7f1298afac4.jpg'
>>> chapter.format_url("1-3a604117709612f29d1a2d21612822f676bcb38a4f378e73fec2c7f1298afac4.jpg")
'https://agrfaez4v18ee.rmhkd98sb0x3y.mangadex.network:443/Pgx5XF_-KmSobNizAJay9CRTHUaK3nH2VPnM4gFCu7mtib8YThA7EkGlfSTquIFsVGMemzXSTL5lNY4B5sLWClLakIt9qPKJhXD6l8tcUGR30u0TB7YxcdxWvIEMMxCz00g3gGgzxjKdfZAoPJQzz6a4QvygcRR7Rs7X46vNa0J4a8D00081dQPF-WF5Aezd7XejgvRs67x950jcGNl0rnphp8Mmcg/data/7d68dbe3f684dc4c1a68d98179037aa6/1-3a604117709612f29d1a2d21612822f676bcb38a4f378e73fec2c7f1298afac4.jpg'
````
These URLs will lead you to the page:
![url test demo](https://api.proxymiity.fr/github/Proxymiity/MangaDex.py/wiki_mdah1.png)

However, **you need to take this into consideration** when using the pages system:
- Tokens for these pages expires after ~5 minutes. When these will be expired, you won't be able to browse them. To counter that, you can use [`Chapter.refresh()`](https://github.com/Proxymiity/MangaDex.py/wiki/Chapter#Chapter.refresh).
  This call will regenerate a new token and assign you a new server
- If you can't reach the server, consider using `fallback=True` when calling `get_page` or `format_url`.
- Please, *for the network's sake*, do not spam huge requests to MD@H clients. There is a [tool](https://github.com/Proxymiity/MangaDex.py/wiki/Downloader) included with this repo to download chapters, which minimizes the network load on MD@H clients by only refreshing one time, etc.