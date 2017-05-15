# はじめに
Device Connect システムは、GotAPIの仕様に基づき、マルチOS、マルチプラットフォームのランタイム環境上において、各デバイスを操作するためのAPI (RESTful) を提供します。<br>
これにより、各デバイスとの接続方法・連携方法の利便性を向上することを目的としています。

 Device Connectシステムが提供する機能一覧は以下の通りです。

* 連携可能な周辺機器一覧を表示する機能
* 接続I/F（Bluetooth, BLE, Wi-Fi, NFC）の違いのわかりにくさの解消
* 機器プロファイルによる統一的なAPI
* ユーザによるアプリケーション認可機能
* etc.

<div style="text-align:center">
    <a href="./images/specification/diagram.png" target="_blank">
        <img src="https://github.com/TakayukiHoshi1984/DeviceConnect-Docs/wiki/images/specification/diagram.png" border="0" width="600" style="max-width: 100%" alt="構成図">
    </a>
</div>

## APIリファレンス
Device Connect API のリファレンスは、[DeviceConnect-Spec](https://github.com/TakayukiHoshi1984/DeviceConnect-Spec/wiki/Device-Connect-API-Reference) に移動しました。

## 目次

* [[1. 用語定義|1. Term Definition]]
* [[2. Device Connect 仕様|2. Specification]]
    * [[デザインパターン|Specification-Design-Pattern]]
    * [[API作成ガイドライン|Specification-Api-Guidelines]]
    * [[GotAPI|Specification-GotAPI]]
    * [[Device Connect Manager|Specification-Manager]]
    * [[プラグイン|Specification-Plugin]]
* [[3. プラグインのプロファイルサポート状況|3. DevicePlugin's Support Profile]]
* [[4. プラグインOS対応一覧表|4. Device Plug-in OS Support Version]]
