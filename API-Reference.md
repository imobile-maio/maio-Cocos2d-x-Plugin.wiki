## MaioPlugin Class

### Methods
- [getSdkVersion()](#getsdkversion)
- [setAdTestMode(bool adTestMode)](#setadtestmodebool-adtestmode)
- [start(const std::string &mediaId, MaioListener *listener)](#startconst-stdstring-mediaid-maiolistener-listener)
- [canShow()](#canshow)
- [canShow(const std::string &zoneId)](#canshowconst-stdstring-zoneid)
- [show()](#show)
- [show(const std::string &zoneId)](#showconst-stdstring-zoneid)
- [setListener(MaioListener *listener)](#setlistenermaiolistener-listener)

## MaioListener Class

### Methods
- [onInitialized()](#oninitialized)
- [onChangedCanShow(const std::string &zoneId, const bool newValue)](#onchangedcanshowconst-stdstring-zoneid-const-bool-newvalue)
- [onStartAd(const std::string &zoneId)](#onstartadconst-stdstring-zoneid)
- [onFinishedAd(const std::string &zoneId, const int playtime, const bool skipped, const std::string &rewardParam)](#onfinishedadconst-stdstring-zoneid-const-int-playtime-const-bool-skipped-const-stdstring-rewardparam)
- [onClickedAd(const std::string &zoneId)](#onclickedadconst-stdstring-zoneid)
- [onClosedAd(const std::string &zoneId)](#onclosedadconst-stdstring-zoneid)
- [onFailed(const std::string &zoneId, const FailReason reason)](#onfailedconst-stdstring-zoneid-const-failreason-reason)

### [FailReason Enum](#failreason-enum-1)

## MaioPlugin Class

### Methods
--
#### setAdTestMode(bool adTestMode)
広告の配信テストを行うかどうかを設定します。

##### Parameters
- *adTestMode*

  広告のテスト配信を行う場合には `true` 、 それ以外の場合は `false`。  
  アプリ開発中は `true` にし、ストアに提出する際は `false` にしてください。（既定値は `false`）

##### Declaration

```cpp
static void setAdTestMode(bool adTestMode);
```
--
#### getSdkVersion()
maio SDK のバージョンを返します。

##### Declaration
```cpp
static std::string getSdkVersion();
```
--
#### start(const std::string &mediaId, MaioListener *listener)
SDK のセットアップを開始します。
##### Parameters
- *mediaId*

  管理画面にて発行されるアプリ識別子
- *listener*

  デリゲートを受け取るリスナー
  
##### Declaration

```cpp
static void start(const std::string &mediaId, MaioListener *listener);
```
--
#### canShow()
既定のゾーンの広告表示準備が整っていれば `true` 、そうでなければ `false` を返します。
##### Declaration

```cpp
static bool canShow();
```
--
#### canShow(const std::string &zoneId)
指定したゾーンの広告表示準備が整っていれば `true` 、そうでなければ `false` を返します。
##### Parameters
- *zoneId*

  広告の表示準備が整っているか確認したいゾーンの識別子

##### Declaration

```cpp
static bool canShow(const std::string &zoneId);
```
--
#### show()
既定のゾーンの広告を表示します。

##### Declaration

```cpp
static void show();
```
--
#### show(const std::string &zoneId)
指定したゾーンの広告を表示します。

##### Parameters
- *zoneId*

  広告を表示したいゾーンの識別子

##### Declaration

```cpp
static void show(const std::string &zoneId);
```
--
#### setListener(MaioListener *listener)
イベントを受け取るリスナーをセットします。
イベントを受け取る必要がない場合は、`NULL`を代入してください。

##### Parameters
- *listener*

  セットされるイベントリスナー
  
##### Declaration

```cpp
static void setListener(MaioListener *listener);
```
--

## MaioListener Class

### Methods
--
#### onInitialized()
全てのゾーンの広告表示準備が完了した際に呼ばれます。

##### Declaration

```cpp
virtual void onInitialized();
```
--
#### onChangedCanShow(const std::string &zoneId, const bool newValue)
広告の配信可能状態が変更された際に呼ばれます。

##### Parameters
- *zoneId*

  広告の配信可能状態が変更されたゾーンの識別子
- *newValue*

  変更後のゾーンの状態。`true` なら配信可能

##### Declaration
```cpp
virtual void onChangedCanShow(const std::string &zoneId, const bool newValue);
```
--
#### onStartAd(const std::string &zoneId)
広告が再生される直前に呼ばれます。  
最初の再生開始の直前にのみ呼ばれ、リプレイ再生の直前には呼ばれません。

##### Parameters
- *zoneId*

  広告が表示されるゾーンの識別子

##### Declaration
```cpp
virtual void onStartAd(const std::string &zoneId);
```
--
#### onFinishedAd(const std::string &zoneId, const int playtime, const bool skipped, const std::string &rewardParam)
広告の再生が終了したら呼ばれます。  
最初の再生終了時にのみ呼ばれ、リプレイ再生の終了時には呼ばれません。

##### Parameters
- *zoneId*

  広告を表示したゾーンの識別子

- *playtime*

  動画の再生時間（秒）
- *skipped*

  動画がスキップされていたら `true`、それ以外なら `false`
- *rewardParam*

  ゾーンがリワード型に設定されている場合、予め管理画面にて設定してある任意の文字列パラメータが渡されます。  
  それ以外の場合は*空文字*が返されます。
  
##### Declaration
```cpp
virtual void onFinishedAd(const std::string &zoneId, 
                          const int playtime, 
                          const bool skipped, 
                          const std::string &rewardParam);
```
--
#### onClickedAd(const std::string &zoneId)
広告がタップされ、ストアや外部リンクへ遷移した時に呼ばれます。

##### Parameters
- *zoneId*

  広告がタップされたゾーンの識別子
  
##### Declaration
```cpp
virtual void onClickedAd(const std::string &zoneId);
```
--
#### onClosedAd(const std::string &zoneId)
広告が閉じられた際に呼ばれます。

##### Parameters
- *zoneId*

  広告が閉じられたゾーンの識別子

##### Declaration
```cpp
virtual void onClosedAd(const std::string &zoneId);
```
--
#### onFailed(const std::string &zoneId, const FailReason reason)
SDK 内でエラーを検知した際に呼ばれます。  
発生タイミングは不定ですので、ログ出力やエラー計測以外の**具体的な処理（ビジネスロジック等）を行わないで**下さい。

##### Parameters
- *zoneId*

  エラーに関連するゾーンの識別子。  
  ネットワークエラーなどゾーンに紐づかないエラーの場合には *空文字* が入ります。
- *reason*

  エラーの理由を示す列挙値
  
##### Declaration
```cpp
virtual void onFailed(const std::string &zoneId, const FailReason reason);
```

## FailReason Enum
maio SDK のエラー種別（アプリ側への通知内容）  
- Unknown

  不明なエラー
- AdStockOut

  広告在庫切れ
- NetworkConnection

  ネットワーク接続エラー
- NetworkClient

  HTTP status 4xx クライアントエラー
- NetworkServer

  HTTP status 5xx サーバーエラー
- Sdk

  SDK エラー
- VideoPlayback

  動画再生エラー