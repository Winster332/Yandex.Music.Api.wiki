# Authorize

Authorization is optional for working with the API

For authorization, you can use the following solution:

```C#
 var yandexApi = new YandexMusicApi();
 yandexApi.Authorize("login", "password");
```

login - your yandex login
password - your yandex password

# Proxy

You can use a proxy to interact with the API.
Example:

```C#
yandexApi.UseWebProxy(new ...)
```
Proxy usage is also optional.