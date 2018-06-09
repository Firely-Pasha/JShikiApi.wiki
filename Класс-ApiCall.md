### Описание
Для получения и отправки данных используются методы классов в пакете `net.pagala.JShikiApi.Core`.
В результате выполнения методов возвращаются объекты класса [`ApiCall`](https://github.com/Firely-Pasha/JShikiApi/blob/master/src/main/java/net/pagala/JShikiApi/Core/ApiCall.java).

Объект класса `ApiCall` используется для управления запросом. С помощью него можно выполнить запрос синхронно (`ApiCall.execute()`), асинхронно (`ApiCall.enqueue()`) или отменить его (`ApiCall.cancel()`).

### Синхронный запрос
При выполнении запроса синхронно, возвращается объект класса [`ApiResponse`](https://github.com/Firely-Pasha/JShikiApi/blob/master/src/main/java/net/pagala/JShikiApi/Core/ApiResponse.java). Вызывать метод `ApiCall.execute()` лучше всего в блоке `try`, чтобы соденинение автоматически закрылось.

Пример синхронного запроса:
 
```java
try(ApiResponse<AnimeFull> animeResponse = Animes.get(animeId).execute()) {
    if (animeResponse.isSuccessful()) {   // Проверяем, успешен ли запрос.
        AnimeFull animeFull = animeResponse.body();   // Получаем результат.
        System.out.println(animeFull.getName());
    } else {
        System.out.println(animeResponse.code() + ": " + animeResponse.message());   // Выводим код ответа и сообщение.
        System.out.println("Body: " + animeResponse.prettyRawBody());   // Выводим форматированный JSON-объект (сообщение сервера).
    }
} catch (Exception e) {
    e.printStackTrace();
}
```

### Асинхронный запрос
При выполнении запроса асинхронно, необходимо создать объект, который реализует интерфейс [`ApiCallback`](https://github.com/Firely-Pasha/JShikiApi/blob/master/src/main/java/net/pagala/JShikiApi/Core/ApiCallback.java). 

Список методов интерфейса [`ApiCallback`](https://github.com/Firely-Pasha/JShikiApi/blob/master/src/main/java/net/pagala/JShikiApi/Core/ApiCallback.java):
* Метод `ApiCallback.onFailure()` - вызывается, если при выполнении запроса появится ошибка соединения или любая другая ошибка (`Exception`).
* Метод `ApiCallback.onResponse()` - вызывается, если был получен ответ от сервера. Неважно какой, даже если это ошибка `404`.

Что важно знать про эти методы:
* Они выполняются **не в главном** потоке.
* Соединение закрывется **сразу же** после выполнения метода `ApiCallback.onResponse()`. 

Пример асинхронного запроса:
```java
Animes.get(animeId).enqueue(new ApiCallback<AnimeFull>() {
    @Override
    public void onFailure(ApiCall<AnimeFull> call, Throwable t) {
        t.printStackTrace();
    }

    @Override
    public void onResponse(ApiCall<AnimeFull> call, ApiResponse<AnimeFull> response) {
        if (response.isSuccessful()) {   // Проверяем, успешен ли запрос.
            AnimeFull anime = response.body();    // Получаем результат.
            System.out.println(anime.getName());
        } else {
            System.out.println(response.code() + ": " + response.message());   // Выводим код ответа и сообщение.
            System.out.println("Body: " + response.prettyRawBody());   // Выводим форматированный JSON-объект (сообщение сервера).
        }
    }
});
```