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


## 目次

* [[1. 用語定義|1. Term Definition]]
* [[2. Device Connect 仕様|2. Specification]]
    * [[APIガイドライン|Specification-Api-Guidelines]]
    * [[デザインパターン|Specification-Design-Pattern]]
    * [[GotAPI|Specification-GotAPI]]
    * [[Device Connect Manager|Specification-Manager]]
    * [[プラグイン|Specification-Plugin]]
* [[3. プラグインのプロファイルサポート状況|3. DevicePlugin's Support Profile]]
    * [[AllJoyn(Light)|AllJoyn-SupportProfiles]]
    * [[Android Wear|Android-Wear-SupportProfiles]]
    * [[AWSIoT|AWSIoT-SupportProfiles]]
    * [[ChromeCast|ChromeCast-SupportProfiles]]
    * [[F-PLUG|F-PLUG-SupportProfiles]]
    * [[Fabo|Fabo-SupportProfiles]]
    * [[HeartRate(BLE)|HeartRate-BLE-SupportProfiles]]
    * [[Hitoe|Hitoe-SupportProfiles]]
    * [[Host|Host-SupportProfiles]]
    * [[Hue|Hue-SupportProfiles]]
    * [[HVC-C2W|HVC-C2W-SupportProfiles]]
    * [[HVC-P|HVC-P-SupportProfiles]]
    * [[HVC|HVC-SupportProfiles]]
    * [[IRKit|IRKit-SupportProfiles]]
    * [[Kadecot|Kadecot-SupportProfiles]]
    * [[Linking|Linking-SupportProfiles]]
    * [[Pebble|Pebble-SupportProfiles]]
    * [[SlackMessageHook|SlackMessageHook-SupportProfiles]]
    * [[Sony Camera|Sony-Camera-SupportProfiles]]
    * [[Sony SmartWatch|Sony-SmartWatch-SupportProfiles]]
    * [[Sphero|Sphero-SupportProfiles]]
    * [[Theta|Theta-SupportProfiles]]
    * [[UVC|UVC-SupportProfiles]]
    * [[WebRTC|WebRTC-SupportProfiles]]
* [[4. プラグインOS対応一覧表|4. Device Plug-in OS Support Version]]
