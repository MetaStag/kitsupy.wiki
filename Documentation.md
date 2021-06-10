As stated in [Home](https://github.com/MetaStag/Pykitsu/wiki), there are a total of 4 functions available, `trending()`, `search()`, `get_info()` and `get_family()`

### trending(category)
As it's name suggests, this function returns the trending anime/manga in a dictionary, with the keys being the id's of the title. This id can then be used to get explicit (more) information on the title, in `get_info()`.

It takes in an argument, `category`, which is a string, either 'anime' or 'manga', pass in anything else and it will give a `ValueError`.

If you pass in 'anime', it will return trending anime, and if you pass in 'manga', it will return trending manga. Pretty straightforward, right?

Here's an example of the response it gives:
```python
>>> pykitsu.trending('anime')
{'41370': 'Kimetsu no Yaiba', '12': 'One Piece', '7442': 'Attack on Titan', '6448': 'Hunter x Hunter (2011)', '11469': 'Boku no Hero Academia', '13881': 'Boku no Hero Academia 3', '12268': 'Boku no Hero Academia 2', '1555': 'Naruto: Shippuuden', '1376': 'Death Note', '13569': 'Attack on Titan Season 3'}
```
---

### search(category, query)
As it's name suggests, this function searches for the search query, and spits out a dictionary where the keys are the id's of the results (values).

The `category` argument has to be any of 'anime', 'manga', 'users', 'characters' (DO NOT forget to include the "s" at the end of characters, simply character will not work). If the argument isn't any of these, it will give another `ValueError`.

Note that `category` is case-insensitive (it's made lowercase in all cases), so 'anime', 'ANIME', 'aNiMe' are all valid.

The `query` is a string containing what you want to search, it can be the name of any anime/manga/user/character.

The first key-value pair in the dictionary will be the number of results you get, in the case that the search returned 0 results, the dictionary will looks like this: `{'count': 0}`

Here's an example response it gives, when the search returns results:
```python
>>> pykitsu.search('anime', 'Tokyo Ghoul')
{'count': 688, '9135': 'Tokyo Ghoul √A', '8271': 'Tokyo Ghoul', '10789': 'Tokyo Ghoul: "Jack"', '11294': 'Tokyo Ghoul: "Pinto"', '13929': 'Tokyo Ghoul:re', '41359': 'Tokyo Ghoul:re 2', '681': 'Tokyo Godfathers', '7359': 'Tokyo Ravens', '7706': 'Tokyo ESP', '2447': 'Tsubasa: Tokyo Revelations'}
```
Note that even though `count` says 688 results were returned, the dictionary will only have the top 10 results.

---

The next (and last) two functions requires you to input an id, which you can get from the above (and first) two functions.

### get_info(category, id)
This function returns info on a specific anime/manga/character/bunch of other things, based on the id.

There are a lot of categories supported (in this function only), here's the list of them:
```py
['anime', 'manga', 'episodes', 'chapters', 'categories',
'category-favorites', 'anime-characters', 'manga-characters', 'characters', 'streamers',
'streaming-links', 'users', 'user-roles', 'favorites', 'follows',
'linked-accounts', 'blocks', 'profile-link-sites', 'profile-links', 'roles',
'stats', 'library-entries', 'library-entry-logs', 'library-events', 'list-imports',
'media-reaction-votes', 'media-reactions', 'review-likes', 'reviews', 'posts',
'post-likes', 'post-follows', 'comments', 'comment-likes', 'anime-productions',
'anime-staff', 'manga-staff', 'producers', 'people', 'castings',
'group-action-logs', 'group-bans', 'group-invites', 'group-member-notes', 'group-members',
'group-neighbors', 'group-permissions', 'group-reports', 'group-ticket-messages', 'group-tickets',
'leader-chat-messages', 'reports', 'site-announcements']
```
As you might have realized, a lot of them are kinda unnecessary and not really required, unless you were making a full-fledged client which has everything. Still, they are included for the sake of being included.

The main ones you'll most probably work with are 'anime', 'manga', 'characters' and maybe 'users'. And as always, `category` is case-insensitive.

If you enter in an invalid category (anything not from this list), you will get yet another `ValueError`.

The `id` has to be an integer, in the case it's not, or the id is invalid (doesn't point to a title of the corresponding category), you will get a `KeyError`.

Here's an example of the response it gives:
```py
>>> # MINOR SPOILERS for bakemonogatari in synopsis/description
>>> pykitsu.get_info('anime', 3919)
{'createdAt': '2013-02-20T17:00:18.998Z', 'updatedAt': '2021-06-10T09:12:50.765Z', 'slug': 'bakemonogatari', 'synopsis': "Koyomi Araragi, a third-year high school student, manages to survive a vampire attack with the help of Meme Oshino, a strange man residing in an abandoned building. Though being saved from vampirism and now a human again, several side effects such as superhuman healing abilities and enhanced vision still remain. Regardless, Araragi tries to live the life of a normal student, with the help of his friend and the class president, Tsubasa Hanekawa.\nWhen fellow classmate Hitagi Senjougahara falls down the stairs and is caught by Araragi, the boy realizes that the girl is unnaturally weightless. Despite Senjougahara's protests, Araragi insists he help her, deciding to enlist the aid of Oshino, the very man who had once helped him with his own predicament.\nThrough several tales involving demons and gods, Bakemonogatari follows Araragi as he attempts to help those who suffer from supernatural maladies.\n\n[Written by MAL Rewrite] ", 'description': "Koyomi Araragi, a third-year high school student, manages to survive a vampire attack with the help of Meme Oshino, a strange man residing in an abandoned building. Though being saved from vampirism and now a human again, several side effects such as superhuman healing abilities and enhanced vision still remain. Regardless, Araragi tries to live the life of a normal student, with the help of his friend and the class president, Tsubasa Hanekawa.\nWhen fellow classmate Hitagi Senjougahara falls down the stairs and is caught by Araragi, the boy realizes that the girl is unnaturally weightless. Despite Senjougahara's protests, Araragi insists he help her, deciding to enlist the aid of Oshino, the very man who had once helped him with his own predicament.\nThrough several tales involving demons and gods, Bakemonogatari follows Araragi as he attempts to help those who suffer from supernatural maladies.\n\n[Written by MAL Rewrite] ", 'coverImageTopOffset': 20, 'titles': {'en': 'Bakemonogatari', 'en_jp': 'Bakemonogatari', 'ja_jp': '化物語'}, 'canonicalTitle': 'Bakemonogatari', 'abbreviatedTitles': ['Ghostory'], 'averageRating': '82.17', 'ratingFrequencies': {'2': '1175', '3': '20', '4': '185', '5': '15', '6': '210', '7': '25', '8': '1762', '9': '30', '10': '810', '11': '56', '12': '2047', '13': '155', '14': '7088', '15': '322', '16': '10366', '17': '638', '18': '10455', '19': '397', '20': '16288'}, 'userCount': 90765, 'favoritesCount': 3224, 'startDate': '2009-07-03', 'endDate': '2010-06-25', 'nextRelease': None, 'popularityRank': 60, 'ratingRank': 123, 'ageRating': 'R', 'ageRatingGuide': '17+ (violence & profanity)', 'subtype': 'TV', 'status': 'finished', 'tba': '', 'posterImage': {'tiny': 'https://media.kitsu.io/anime/poster_images/3919/tiny.jpg?1597699082', 'small': 'https://media.kitsu.io/anime/poster_images/3919/small.jpg?1597699082', 'medium': 'https://media.kitsu.io/anime/poster_images/3919/medium.jpg?1597699082', 'large': 'https://media.kitsu.io/anime/poster_images/3919/large.jpg?1597699082', 'original': 'https://media.kitsu.io/anime/poster_images/3919/original.jpg?1597699082', 'meta': {'dimensions': {'tiny': {'width': 110, 'height': 156}, 'small': {'width': 284, 'height': 402}, 'medium': {'width': 390, 'height': 554}, 'large': {'width': 550, 'height': 780}}}}, 'coverImage': {'tiny': 'https://media.kitsu.io/anime/cover_images/3919/tiny.jpg?1597701683', 'small': 'https://media.kitsu.io/anime/cover_images/3919/small.jpg?1597701683', 'large': 'https://media.kitsu.io/anime/cover_images/3919/large.jpg?1597701683', 'original': 'https://media.kitsu.io/anime/cover_images/3919/original.jpg?1597701683', 'meta': {'dimensions': {'tiny': {'width': 840, 'height': 200}, 'small': {'width': 1680, 'height': 400}, 'large': {'width': 3360, 'height': 800}}}}, 'episodeCount': 15, 'episodeLength': 24, 'totalLength': 360, 'youtubeVideoId': 'PugZi9QKL64', 'showType': 'TV', 'nsfw': False}
```
---

### get_family(category, id)
This function does either of two things based on the category, if the category is anime/manga, it will return a dictionary containing the characters that feature in it, along with their respective id's of course, so that you can get more info on them through `get_info()`. On the other hand, if the category is character, it will return a dictionary containing all the titles (anime/manga) he/she has featured in.

If the category is invalid (i.e, not 'anime', 'manga', 'character'), you will get.... you guessed it, another `ValueError` :partying_face:

And just like always, `category` is case-insensitive.

If the `id` is not an integer, or it's invalid (doesn't point to a title of the corresponding category), you get a... no, not `ValueError`, it's `KeyError`.

**Please** note that this function will take a little more time than others to execute, as it has to scrape the names out of all the results. For example, if we search for all the characters in an anime, it will have to open all the json responses of the characters, and get their names from there. In all the other functions, only one json had to be parsed, but in this one, the number can go as high as 11 (one for the anime we inputted, the other 10 for characters, in our example)

Here's an example of the response it gives:
```py
>>> pykitsu.get_family('anime', 3919)
{'27161': 'Mayoi Hachikuji', '27162': 'Tsubasa Hanekawa', '27163': 'Suruga Kanbaru', '27166': 'Nadeko Sengoku', '27158': 'Hitagi Senjougahara', '27160': 'Tsukihi Araragi', '27159': 'Karen Araragi', '27164': 'Meme Oshino', '27165': 'Shinobu Oshino', '27167': 'Father Senjougahara'}
```
