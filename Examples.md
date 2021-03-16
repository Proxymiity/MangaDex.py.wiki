For every example, this guide will be importing the MangaDexPy and put the client in a variable named `cli`.
````python
import MangaDexPy
cli = MangaDexPy.MangaDex()
````

***

### Get all covers for a Manga
````python
def get_covers_for(manga_id: int):
    # Asking the API about that manga with id manga_id
    manga = cli.get_manga(manga_id)
    # Printing a message with manga.title, the Manga's title
    print("Getting covers for " + manga.title)
    # Printing a message with manga.cover, the Main cover for that manga
    print("Main cover URL: " + manga.cover)
    # Call manga.get_covers(), which returns an Array of Dicts that we iterate over
    for cover in manga.get_covers():
        # Getting the "volume" and "url" properties of this Dict
        print("Volume " + str(cover["volume"]) + "'s cover: " + cover["url"])
````

````
>>> get_covers_for(1)
Getting covers for Tower of God
Main cover URL: https://mangadex.org/images/manga/1.jpg
Volume 1's cover: https://mangadex.org/images/covers/1v1.jpg
Volume 2's cover: https://mangadex.org/images/covers/1v2.jpg
Volume 3's cover: https://mangadex.org/images/covers/1v3.jpg
Volume 4's cover: https://mangadex.org/images/covers/1v4.jpg
````

***

### Get all dropped mangas that are not hentai for an user
````python
def get_dropped_for_user(user_id: int):
    # Asking the API about Safe For Work mangas that are dropped
    user = cli.get_user(user_id)
    dropped_list = cli.get_user_list(user_id, follow_type=5, hentai_mode=0)
    # Printing a message with user.username, the User's username and the number of dropped mangas
    # The number of items in dropped_list, or a list with zero items (zero)
    print(user.username + "'s dropped mangas - " + str(len(dropped_list or [])) + " dropped mangas")
    # Testing if this user has dropped manga
    if not dropped_list:
        print("--- No dropped mangas ---")
    else:
        # Iterate over the mangas in the list
        for manga in dropped_list:
            # For each manga, show its title, volume and chapter. If the user has rated this manga, show its rating.
            # Else, show "?"
            print(manga.title + " dropped at Vol." + manga.user_volume + " Chap." + manga.user_chapter + "\n" +
                  user.username + " rated it " + (manga.user_rating or "?") + "/10.")
````

````
>>> get_dropped_for_user(2)
Holo's dropped mangas - 2 dropped mangas
Boku no Hero Academia dropped at Vol.0 Chap.98
Holo rated it ?/10.
Pop Team Epic dropped at Vol.0 Chap.0
Holo rated it ?/10.
>>> get_dropped_for_user(3)
ixlone's dropped mangas - 0 dropped mangas
--- No dropped mangas ---
````

***

### Error management (404s, etc.)
This is coming with v1.0.2