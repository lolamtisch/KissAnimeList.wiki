
___
## ***CURRENTLY UNDER CONSTRUCTION***
___
## **KissAnimeList** [![GitHub](https://www.google.com/s2/favicons?domain=github.com "GitHub")](https://github.com/lolamtisch/KissAnimeList)[![Discord](https://www.google.com/s2/favicons?domain=discordapp.com "Discord")](https://discord.gg/cTH4yaw)

![](https://raw.githubusercontent.com/Franciscoseipel/Mal-for-Kissanime-Greasymonkey-/master/Screenshots/overview.png)

<br>

#### **Supported Pages**

| Anime                                    | Manga                                 |
| ---------------------------------------- | ------------------------------------- |
| [![KissAnime](https://i.imgur.com/MAC8he1.png "KissAnime")](http://kissanime.ru) [kissanime.ru](http://kissanime.ru)      | [![KissManga](https://i.imgur.com/3JMsEwC.png "KissManga")](http://kissmanga.com) [kissmanga.com](http://kissmanga.com) |
| [![9anime](https://i.imgur.com/wV0X6xi.png "9anime")](http://9anime.to)  [9anime.to](http://9anime.to)            |                                       |
| [![MasterAni.me](https://i.imgur.com/lZi96x1.png "MasterAni.me")](http://masterani.me)  [masterani.me](http://masterani.me)      |                                       |
| [![CrunchyRoll](https://i.imgur.com/wmHJXyV.png "CrunchyRoll")](http://crunchyroll.com) [crunchyroll.com](http://crunchyroll.com) |                                       |
| [![GoGoAnime](https://i.imgur.com/0vm8QhC.png "GoGoAnime")](http://gogoanime.tv/io) [gogoanime.tv/io](http://gogoanime.tv/io) |                                       |

<br>

#### **Auto-tracking**

- auto-increment watched episodes/read chapters

- Automatically adds beginning and finishing dates

- Automatically manages rewatches (*MAL entry needs to be completed, and you must be on the episode#1/chapter#1 page*)

<br>

#### **MyAnimeList**

![img](https://raw.githubusercontent.com/Franciscoseipel/Mal-for-Kissanime-Greasymonkey-/master/Screenshots/Myanimelist_sidebar.png)

- Adds oneklick search links
- Shows direct links using a Database.

```
Database: (28.09.2017)
kissanime 4425 / ~7500
kissmanga 2093 / ~12500
masterani 856 / ~2500
9anime 99% / ~7500
crunchyroll 99% / ~1000
gogoanime 134 / ~4000
```

![img](https://raw.githubusercontent.com/Franciscoseipel/Mal-for-Kissanime-Greasymonkey-/master/Screenshots/continue%20watching.png)

- Displays the last opened viewing page and a link to the next episode on your MAL Bookmarks page
  (*This uses MAL's Tag System*)

<br>

#### **miniMAL**

![img](https://raw.githubusercontent.com/Franciscoseipel/Mal-for-Kissanime-Greasymonkey-/master/Screenshots/miniMAL.png)

- Shows a small overview of the anime/manga you currently have open, using data from MAL 
- Has an optional "anime search"-function
- Shows your "MyAnimeList Bookmark-list"
- Contains the settings page

<br>

#### **Wrong Recognition**

| Wrong MAL entry                          | Wrong offset                             |
| ---------------------------------------- | ---------------------------------------- |
| [![](https://github.com/Franciscoseipel/Mal-for-Kissanime-Greasymonkey-/raw/master/Screenshots/Wrong%20recognition.gif)](https://i.imgur.com/j7B2e33.gifv) | [![](https://github.com/Franciscoseipel/Mal-for-Kissanime-Greasymonkey-/raw/master/Screenshots/offset.gif)](https://i.imgur.com/VIPMdgp.gifv) |

<br>

#### **KissAnime exclusive feature**

- MAL-Bookmarks

![img](https://raw.githubusercontent.com/Franciscoseipel/Mal-for-Kissanime-Greasymonkey-/master/Screenshots/Bookmark_list.png)

- add/remove bookmarks = plan to watch/dropped on MAL

<br>

#### **Important information**

- Uses the login state of the browsers MAL session (*Log in credentials never needed*)
- Should work with any Ajax episode loading user scripts (*[NoKissReload CAPTCHA SKIP\]*](https://greasyfork.org/en/scripts/27780-nokissreload-captcha-skip))
- **! The first time executing the script, it will ask you to allow a domain !**
  - _This is because there are many google domains (.com .en .de ...) and I didn't add all of them_

<br>

#### **Usage**

Just install the Script, and make sure that you are logged in on MyAnimeList.  


| **Tested with**                          | **Works on** (*Community feedback*)      | **Bookmarks not working on**             |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| Chrome: [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) | Vivaldi: [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) [<u>v0.86.7 - 21.06.2017 - Steven Dino Windfeld</u>] | Firefox: [Greasemonkey](https://addons.mozilla.org/de/firefox/addon/greasemonkey/) |
| Firefox: [Tampermonkey](https://addons.mozilla.org/de/firefox/addon/tampermonkey/) |                                          |                                          |
| Android: (*Only works on [Firefox](https://play.google.com/store/apps/details?id=org.mozilla.firefox) with using the extension: [usi (User\|Unified Script Injector)](https://addons.mozilla.org/en-GB/android/addon/userunified-script-injector/)*) |                                          |                                          |

<br>

| **Bugs or Questions?**                   | **My other Scripts**                     | **Recommendations**                      |
| ---------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| [Report Issue](https://github.com/lolamtisch/KissAnimeList/issues) or [lolamtisch@gmail.com](mailto:lolamtisch@gmail.com) | [KissThumbnails](https://greasyfork.org/de/scripts/26297-kissthumbnails) <br> [![KissThumbnails](https://i.imgur.com/B3wgPMc.png "KissThumbnails")](https://greasyfork.org/scripts/26297-kissthumbnails/code/KissThumbnails.user.js) | [Manga Loader](https://greasyfork.org/de/scripts/692-manga-loader) <br> [![Manga Loader](https://i.imgur.com/B3wgPMc.png "Manga Loader")](https://greasyfork.org/scripts/692-manga-loader/code/Manga%20Loader.user.js) |
|  | [NoKissReload - CAPTCHA SKIP](https://greasyfork.org/en/scripts/27780-nokissreload-captcha-skip) <br> [![NoKissReload - CAPTCHA SKIP](https://i.imgur.com/B3wgPMc.png "NoKissReload - CAPTCHA SKIP")](https://greasyfork.org/scripts/27780-nokissreload-captcha-skip/code/NoKissReload%20%5BCAPTCHA%20SKIP%5D.user.js) | [KissAnime Auto Captcha](https://greasyfork.org/de/scripts/30964-kissanime-auto-captcha) <br> [![KissAnime Auto Captcha](https://i.imgur.com/B3wgPMc.png "KissAnime Auto Captcha")](https://greasyfork.org/scripts/30964-kissanime-auto-captcha/code/KissAnime%20Auto%20Captcha.user.js) |
|  | [Intro skipper](https://greasyfork.org/en/scripts/33779-intro-skipper) <br> [![Intro skipper](https://i.imgur.com/B3wgPMc.png "Intro skipper")](https://greasyfork.org/scripts/33779-intro-skipper/code/Intro%20skipper.user.js) |  |