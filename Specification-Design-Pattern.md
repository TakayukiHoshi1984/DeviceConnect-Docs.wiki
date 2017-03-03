# APIアクセスデザインパターン
Device Connectシステムでは、シンプルで手軽なHTTP通信(REST)と、効率的なWebSocket通信によるイベント処理を行い、ウェアラブルデバイスやIoTデバイスなどの操作を行います。<br>

Device Connectシステムは、以下の3つのデザインパターンの基本設計に基づきます。

* One shot data
* Event driven data
* Streaming data

## One shot data
シンプルなHTTP通信(REST)でDevice Conenct Managerにアクセスすることで、ウェアラブルデバイスやIoTデバイスの情報を取得、操作を行います。

```
例) アクセスした瞬間の心拍センサーの値を取得
```
<div style="text-align:center">
    <a href="images/specification/sequence_rest_success.png" target="_blank">
        <img src="images/specification/sequence_rest_success.png" border="0" width="400" alt="Sequence of One shot data" />
    </a>
</div>

## Event driven data
WebSocketを使用して、ウェアラブルデバイスやIoTデバイスで発生するイベントを連続的に受信します。<br>

```
例) 心拍センサーの値に変化があった瞬間の値を連続的に自動取得
```

<div style="text-align:center">
    <a href="images/specification/sequence_event_success.png" target="_blank">
        <img src="images/specification/sequence_event_success.png" border="0" width="400" alt="Sequence of Event data" />
    </a>
</div>

## Streaming data
各プラグインがWebサーバを立ち上げたURIをアプリケーションに中継します。<br>
アプリケーションでは、受け取ったURIを直接参照することで、Device Connect Managerを経由せずに映像リソースなどのデータを受信します。

```
例) カメラ映像を要求した場合に、OSやGotAPIの内部構造を経由せずに映像リソースとしてアプリケーションから直接利用
```

<div style="text-align:center">
    <a href="images/specification/sequence_stream_success.png" target="_blank">
        <img src="images/specification/sequence_stream_success.png" border="0" width="500"alt="Sequence of Streaming data" />
    </a>
</div>

アプリケーションと各プラグインが立ち上げたWebサーバ間の通信においては、特に規定は行なっていません。<br>
プラグインの仕様に合わせて、アプリケーションが処理する必要があります。