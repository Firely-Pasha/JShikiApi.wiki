### Описание
Для некоторых методов нужна авторизация, иначе будет ошибка "401". 
Если поле `Shikimori.accessToken` недействительно и отлично от `null`, то такая ошибка будет при любом запросе.

### Авторизация
 1. Для начала необходимо инициализировать `clientId`, `clientSecret` и `redirectUri` в классе `Shikimori`.
 2. Дальше нужно перенаправить пользователя по адресу [https://shikimori.org/oauth/authorize](https://shikimori.org/oauth/authorize), передав следующие параметры:
    * `CLIENT_ID` - идентификатор приложения.
    * `REDIRECT_URI` - адрес, на который будет переадресован пользователь после прохождения авторизации. Для мобильных и standalone приложений значение параметра должно быть равно `urn:ietf:wg:oauth:2.0:oob`.
    * `RESPONSE_TYPE` - тип ответа, который необходимо получить. Укажите `code`.
    
    Пример: 
    ```url
    https://shikimori.org/oauth/authorize?client_id=CLIENT_ID&redirect_uri=REDIRECT_URI&response_type=code
    ```
 3. Пользователь должен разрешить доступ приложению к его аккаунту.
 4. После разрешения доступа пользователь будет перенаправлен на `https://shikimori.org/oauth/authorize/AUTHORIZATION_CODE`.
 5. Дальше нужно выполнить запрос `Shikimori.requestAccessToken(String authorizationCode)` (где `authorizationCode` - это ключ `AUTHORIZATION_CODE`, полученный в п. 4) и получить `OAuthToken oAuthToken`. 
 6. Где-нибудь сохранить параметры `oAuthToken` (`String accessToken`, `int expiresIn`, `String refreshToken`, `Date createdAt`).
 7. Инициализировать `accessToken` с помощью метода `Shikimori.setAccessToken()`.

**Время жизни токена: 24 часа.**

Если авторизация прошла успешно, то такие методы как `Users.whoAmI()` будут корректно работать. 

Если программа была перезапущена, но времени прошло меньше 24-х часов, то, если значение из `String accessToken` из Авторизации п. 6 было сохранено, для доступа к защищенным данным пользователя достаточно использовать метод `Shikimori.setAccessToken(String accessToken)`.

### Обновление `accessToken`
 1. Для начала необходимо инициализировать `clientId`, `clientSecret` в классе `Shikimori`.
 2. C помощью сохраненного `refreshToken` из Авторизации п. 6, выполнить запрос `Shikimori.refreshToken(String refreshToken)` и получить `OAuthToken oAuthToken`.
 3. Где-нибудь сохранить параметры `oAuthToken`.
 4. Инициализировать `accessToken` с помощью метода `Shikimori.setAccessToken()`.

[Дополнительная информация и регистрация приложения.](https://shikimori.org/oauth)