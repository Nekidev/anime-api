# The Anime API Project

[![ko-fi](https://img.shields.io/badge/Ko--fi-F16061?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/G2G6I3GT1) [![Coinbase](https://img.shields.io/badge/Coinbase-0052FF?style=for-the-badge&logo=Coinbase&logoColor=white)](https://nyekipy.cb.id)

![Loli count](https://count.getloli.com/get/@anime-api?theme=gelbooru)

The Anime API is a collection of wrappers for different types of free anime-related APIs. [Join our Discord server](https://discord.gg/PgQnuM3YnM).

## Why anime-api (and not others)?

There are several reasons why would you prefer using anime-api:

-   **Intuitive**: anime-api is designed to be intuitive. Supports autocompletion everywhere.
-   **Complete**: Every actively supported API has no feature left apart.
-   **Simple**: Get all the anime information you want with a single line of code.
-   **Legal**: I shouldn't need to say this, but all the APIs are legal. (no free streaming services/others)
-   **Actively supported**: Get new releases (with new API wrappers) every now and then.

## Installation

Using Poetry:

```
poetry add anime-api
```

Using pip:

```
pip install anime-api
```

## Documentation

The full documentation can be found [here](https://github.com/Nekidev/anime-api/tree/main/docs).

## APIs

These are the currently supported and planned to add support for APIs:

| Name                        | API Documentation                                                                   | Available |
| --------------------------- | ----------------------------------------------------------------------------------- | --------- |
| Anime Facts Rest API        | [Documentation](https://chandan-02.github.io/anime-facts-rest-api/)                 | ✅        |
| Trace.moe                   | [Documentation](https://soruly.github.io/trace.moe-api/)                            | ✅        |
| Animechan                   | [Documentation](https://animechan.xyz/docs)                                         | ✅        |
| Jikan (MyAnimeList)         | [Documentation](https://jikan.docs.apiary.io/)                                      | ❌        |
| Waifu Pics                  | [Documentation](https://waifu.pics/docs)                                            | ✅        |
| Studio Ghibli API           | [Documentation](https://ghibliapi.herokuapp.com/)                                   | ✅        |
| Kitsu                       | [Documentation](https://kitsu.docs.apiary.io/)                                      | ❌        |
| AniList                     | [Documentation](https://anilist.gitbook.io/anilist-apiv2-docs/)                     | ❌        |
| AniDB                       | [Documentation](https://wiki.anidb.net/w/API)                                       | ❌        |
| Kyoko                       | [Documentation](https://github.com/Elliottophellia/kyoko)                           | ✅        |
| Animu                       | [Documentation](https://docs.waifu.it/)                                             | ✅        |
| Anisearch                   | [Documentation](https://anisearch.com/developers)                                   | ❌        |
| Anime News Network          | [Documentation](https://www.animenewsnetwork.com/encyclopedia/api.php)              | ❌        |
| Notify.moe (Anime Notifier) | [Documentation](https://notify.moe/api)                                             | ❌        |
| Hmtai                       | [Documentation](https://hmtai.hatsunia.cfd/v2/endpoints)                            | ✅        |
| Nekos.life                  | [Documentation](https://github.com/Nekos-life/nekos.py)                             | ✅        |
| NekoBot                     | [Documentation](https://docs.nekobot.xyz/)                                          | ✅        |
| Neko-Love                   | [Documentation](https://docs.neko-love.xyz/)                                        | ✅        |
| Nekos.best                  | [Documentation](https://docs.nekos.best/)                                           | ✅        |
| Nekos.moe                   | [Documentation](https://docs.nekos.moe/)                                            | ✅        |
| Shikimori                   | [Documentation](https://shikimori.one/api/doc)                                      | ❌        |
| MangaDex                    | [Documentation](https://api.mangadex.org/docs.html)                                 | ❌        |
| Danbooru                    | [Documentation](https://danbooru.donmai.us/wiki_pages/help:api)                     | ❌        |
| Yandere                     | [Documentation](https://yande.re/help/api)                                          | ❌        |
| Konachan                    | [Documentation](https://konachan.com/help/api)                                      | ❌        |
| Waifu.im                    | [Documentation](https://github.com/Waifu-im/waifu-api)                              | ✅        |
| Catboys                     | [Documentation](https://catboys.com/api)                                            | ✅        |
| Anime Character Database    | [Documentation](http://wiki.animecharactersdatabase.com/index.php?title=API_Access) | ❌        |
| Nekos API                   | [Documentation](https://v1.nekosapi.com/docs/rest-api/endpoints)                    | ✅        |

### APIs by feature

You know what you want to do, but have no idea of what API will work for you? This list orders the APIs by features. See which fits you best!

#### Images

-   Nekos API:
    -   Thousands of anime images
    -   Lots of image metadata
    -   Actively developed (frequent new features, images, categories, and more)
    -   100% open-source
    -   `v2.0.0` in its way
    -   Official Python wrapper (this!)
    -   Completely free
-   Animu:
    -   Tons of anime gifs and images
    -   Get reaction gifs from +60 different categories
    -   Completely free
-   Hmtai:
    -   Tons of anime gifs and images
    -   SFW and NSFW images
    -   Get random images from +70 different categories
    -   Completely free
-   Nekos.life
    -   Lots of different neko pics
    -   Get random neko images from +20 different categories
    -   Completely free
-   Waifu.pics
    -   Lots of different waifu images
    -   Get random images from +30 categories
    -   SFW and NSFW images
    -   Get 30 different images with a single API call
    -   Get a different image every time
    -   Completely free
-   NekoBot
    -   Lots of different neko images
    -   Image generation (memes, ships, etc.)
    -   Get random images from 30 different categories
    -   SFW and NSFW images
    -   Completely free
-   Nekos.moe
    -   Lots of different neko images
    -   Advanced image search
    -   Upload images
    -   Like and favorite images
    -   SFW and NSFW images
    -   Get any amount of random images
    -   Completely free
-   Nekos.best
    -   Lots of different neko images
    -   Get random images from +35 different categories
    -   Get many random images with a single API call
    -   Search for images by category, format and more
    -   Fully SFW
    -   99.9% uptime
    -   Fast response times
    -   Get all image's source
    -   Completely free
-   Waifu.im
    - Get random images from 20+ different categories
    - Get many random images with a single API call
    - Search for images by category, format and more
    - SFW + NSFW
    - Lot of self hosted forks
    - Active community forks

#### Facts

-   Anime Facts Rest API:
    -   Lots of different anime facts
    -   Get random fact from an anime
    -   Save fact ID and refetch the fact later
    -   Get a list of all available animes
    -   Completely free
-   Animu:
    -   Lots of anime facts
    -   Get random anime facts
    -   Completely free
-   Kyoko:
    -   Lots of different anime facts
    -   Get random reaction gifs from 3 different categories
    -   Completely free
-   Nekos.life
    -   Lots of different anime facts
    -   Get random anime facts
    -   Completely free

#### Quotes

-   Animechan:
    -   Lots of different quotes from a large list of characters and animes
    -   Get random anime quotes
    -   Get 10 random anime quotes with a single api call
    -   Search quotes by character name or anime title
    -   Get a list of all available animes
    -   Completely free
-   Animu:
    -   Lots of different anime quotes with information about who said them and where
    -   Get random anime quotes
    -   Completely free.
-   Kyoko:
    -   Lots of different anime quotes
    -   Get random quotes with information about who said them and where
    -   Completely free

#### Waifus

-   Animu:
    -   Lots of different waifus from Video Games, Animes, Movies and more.
    -   Get random waifus with their statistics, source, many images and more.
    -   Completely free

#### Animes

-   Anime Facts Rest API:
    -   Get a list of lots of snake-case anime titles with their images and facts about them
    -   Completely free
-   Animechan:
    -   Get a list of lots of anime titles with random quotes from them
    -   Completely free
-   Studio Ghibli API
    -   Get Studio Ghibli animes with information such as director, producer, etc.
    -   Dynamic loading support
    -   Get super specific anime details such as veichles, locations, people, and species.
    -   Completely free

#### Entertainment

-   Nekos.life
    -   Get an answer from an 8ball with an aditional image of an 8ball showing the answer.
    -   Get a random "why?" question
    -   Completely free

#### Utilities

-   Trace.moe
    -   Find an anime from a screenshot with information about the specific anime, episode and time of the screenshot.
    -   Completely free
-   Nekos.life
    -   Get a random cat text emoji
    -   Generate random names
    -   Owoify text (`hello` => `hewwo`)
    -   Mark text as spoiler (`hello` => `||hello||`) (API endpoint is currently bugged)
    -   Completely free
-   Animu:
    -   Generate a secure password
    -   Completely free

### APIs that will not be supported

-   Illegal anime streaming services
-   Non anime-related APIs
-   APIs that are not APIs (i.e. web scrapping)

## Contributing

Read the following before contributing:

### Adding an API

If you want to add an API to the list, please make sure that:

-   The API is free to use
-   The API is anime-related (or manga-related)
-   You follow the same architecture as the other API wrappers
-   Document the code you write
-   Add all the necessary tests to the `tests` folder

### Fixing an API wrapper

Before fixing an API wrapper, please make sure that:

-   The bug is not being fixed in another PR
-   The bug is actually a bug and not a feature (xd)
-   The bug is not a bug from the API itself
-   You have created an issue. If you have not created an issue, please create one before fixing the bug.

### Requesting a new API

If you want to request a new API, please make sure that:

-   The API is free to use
-   The API is anime-related (or manga-related)
-   It is not already in the list (wether available or not)

Once you have checked this, please create an issue with the following information:

-   The name of the API
-   The API docs link
-   List of all the features the API has

## Mantainers

<table>
  <tr>
    <td style="align:center;">
      <a href="https://github.com/Nekidev">
        <img src="https://avatars.githubusercontent.com/u/84998222?s=256&v=4" height="100" width="100" alt="Nekidev avatar" />
        <br>
        <span>Nekidev</span>
      </a>
    </td>
  </tr>
</table>
