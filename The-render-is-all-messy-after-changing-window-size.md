Remember that you need to supply a buffer depth to `love.window.setMode` function.
When you use that function, your conf.lua values are being reset and replaced with whatever values you supply.

So, in order to avoid something like this:
![messy screen](https://downloader.disk.yandex.ru/preview/bde2311fccc046df68b334be5362ee6ee4f55576643ea9679b6aeb3fef32f790/6019753c/k55zeO1Txtbj_rOjksStrW0MSC6KLgn62JpECgWWLUy_0NHZMeJnJGPoA1gScO3qnhypSWtTJsauN2aihBqG4w%3D%3D?uid=0&filename=%D0%A1%D0%BA%D1%80%D0%B8%D0%BD%D1%88%D0%BE%D1%82%202021-02-02%2014.51.19.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&owner_uid=0&tknv=v2&size=2048x2048)

you should supply that depth buffer size value like so:
```
love.window.setMode(1280, 720, {depth=16})
```
and it'll fix things:
![fixed!](https://downloader.disk.yandex.ru/preview/8cd30a8152013a5f7a163d26b562be5e1ec24fc6c7064a73b2abcb84d91303b0/601975fb/NGF1Z6dYGonh1vlJOqKnAW8urWAH7epfCgQb9Awl6FRRsDH6tH_-FGgy9sbgQuNCHhxjvPC5UZYlQXpgeQsP_Q%3D%3D?uid=0&filename=%D0%A1%D0%BA%D1%80%D0%B8%D0%BD%D1%88%D0%BE%D1%82%202021-02-02%2014.54.51.png&disposition=inline&hash=&limit=0&content_type=image%2Fpng&owner_uid=0&tknv=v2&size=2048x2048)