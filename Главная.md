### Описание пакетов

Для получения и отправки данных используются классы в пакете `net.pagala.JShikiApi.Core`.

Пример:

```java
AnimeFull anime = Animes.get(animeId);

List<Manga> mangaList = Mangas.getList(mangaSearchFilter);

CommentToCreate commentToCreate = new CommentToCreate("Some comment", 1, CommentableType.ANIME);
int newCommentId = Comments.create(commentToCreate);
```

[Авторизация.](https://github.com/Firely-Pasha/JShikiApi/wiki/%D0%90%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F-%D0%B8-%D0%BE%D0%B1%D0%BD%D0%BE%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-accessToken)

За поиск аниме по критериям отвечает `AnimeSearchFilter`, за поиск манги по критериям - `MangaSearchFilter`.

Пример:
```java
AnimeSearchFilter animeSearchFilter = new AnimeSearchFilter();
animeSearchFilter.setLimit(20);
animeSearchFilter.getSeasons().getYes().add(new SeasonYear(Season.SUMMER, 2007));
List<Anime> animeList = Animes.getList(animeSearchFilter);
```

### Описание пакетов
* `Core`- содержит все методы взаимодействия с сайтом. 
* `Filters` - содержит все, что связано с поиском по критериям.
* `Items` - содержит все возвращаемые объекты.
* `RequestItems` - содержит все сложные отправляемые объекты.