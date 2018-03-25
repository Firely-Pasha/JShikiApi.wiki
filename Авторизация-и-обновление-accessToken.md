### Авторизация: 
 1. Для начала необходимо инициализировать `clientId`, `clientSecret` и `redirectUri` в классе `Shikimori`.
 2. Дальше нужно перенаправить пользователя по адресу [https://shikimori.org/oauth/authorize](https://shikimori.org/oauth/authorize), передав следующие параметры:
    * `client_id` - идентификатор приложения
    * `redirect_uri` - адрес, на который будет переадресован пользователь после прохождения авторизации. Для мобильных и standalone приложений значение параметра должно быть равно `urn:ietf:wg:oauth:2.0:oob`.
    * `response_type` - тип ответа, который необходимо получить. Укажите `code`.
 3. Пользователь должен разрешить доступ приложению к его аккаунту.
 4. После разрешения прав доступа пользователь будет перенаправлен на `redirect_uri` с параметром `code`, в котором содержится ключ `autorization_code`.
 5. Дальше нужно получить `AccessToken accessToken` c помощью метода `Shikimori.requestAccessToken(String authorizationCode)`, где `authorizationCode` - это ключ `autorization_code`, полученный в п. 4. 
 6. Где-нибудь сохранить параметры accessToken.

**Время жизни токена: 24 часа.**

Если авторизация прошла успешно, то такие методы как `Users.whoAmI()` будут корректно работать. 

Если программа была перезапущена, но времени прошло меньше 24-х часов, то, если accessToken был сохранен, для доступа к защищенным данным пользователя достаточно использовать метод Shikimori.setAccessToken(String accessToken).

### Обновление `accessToken`:
 1. Для начала необходимо инициализировать `clientId`, `clientSecret` в классе `Shikimori`.
 2. C помощью сохраненного `refreshToken` из Авторизации п. 6 получить `AccessToken accessToken`, используя метод `Shikimori.refreshToken(String refreshToken)`.
 3. Где-нибудь сохранить параметры `accessToken`.

[Дополнительная информация и регистрация приложения.](https://shikimori.org/oauth)