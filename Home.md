
Using api


## Tips

### 拡張でタイマーを使う場合は、setTimeoutではなく alarm APIを使う

- https://developer.mozilla.org/ja/docs/Web/API/WindowOrWorkerGlobalScope/setTimeout#webextension_%E3%81%AE%E3%83%90%E3%83%83%E3%82%AF%E3%82%B0%E3%83%A9%E3%82%A6%E3%83%B3%E3%83%89%E3%83%9A%E3%83%BC%E3%82%B8%E3%81%A8%E3%82%BF%E3%82%A4%E3%83%9E%E3%83%BC

> WebExtension のバックグラウンドページでは、タイマーが正しく動作しません。これはバックグラウンドページが実際には常にロードされたままではないからです。

- https://developer.chrome.com/docs/extensions/reference/alarms/
