# 1. 広告の表示方法

以下は[Setup for iOS](https://github.com/imobile-maio/maio-Cocos2d-x-Plugin/wiki/Setup-for-iOS)または[Setup for Android](https://github.com/imobile-maio/maio-Cocos2d-x-Plugin/wiki/Setup-for-Android)の手順が完了していることを前提とします。

## 1.1 コード実装例

ここでは HelloWorldScene にボタンを配置し、タップされた際に動画を再生する実装を行います。  
ラベル・ロゴを表示するコードは削除し、再生ボタンを設置しています。

* 初期化を行うコードを追加します。

```cpp
// AppDelegate.cpp

// ... 略 ...
// MaioPluginのインポート
#include "MaioPlugin.h"

// MaioPluginの利用宣言
using maio::MaioPlugin;

// ... 略 ...
bool AppDelegate::applicationDidFinishLaunching() {

    // 広告の配信テスト設定を行います。アプリをリリースする際にはコメントアウトしてください。
    MaioPlugin::setAdTestMode(true);
    
    // MaioPlugin の初期化
    // MAIO_MEDIA_ID は、Maio管理画面より割り当てられたメディアIDに差し替えてください。
    // 初期化時点でイベントリスナー用のオブジェクトを生成できる場合、第二引数に指定してください。
    MaioPlugin::start("MAIO_MEDIA_ID", NULL);
    
    // ... 略 ...
}
```

* デリゲートの宣言を行います。

```cpp
// HelloWorldScene.h

// ... 略 ...
// MaioPluginのインポート
#include "MaioPlugin.h"

// デリゲートの設定を行います。
// これによって、プラグインからのイベント通知を取得することが可能になります。
class HelloWorld : public cocos2d::Layer, public maio::MaioListener {
    public:
        // ... 略 ...

        // 動画広告を表示する際に呼び出す関数
        void playCallback();

        // 動画視聴が完了した際のコールバック
        // MaioListenerの仮想関数を上書きしています。
        void onFinishedAd( const char *zoneId, const int playtime, const bool skipped, const char *rewardParam );
};
```

* 再生ボタンの実装と、動画再生後のリワードを付与する処理を実装します。

```cpp
// HelloWorldScene.cpp

// ... 略 ...
using maio::MaioPlugin;

// ... 略 ...
bool HelloWorld::init() {

    // イベントリスナーを設定します。
    MaioPlugin::setListener(this);

    // ... 略 ...
}

// ボタンを押した際のコールバックなど、広告を表示する際にこの関数を呼び出します。
void HelloWorld::playCallback() {
    // canShow が ture の場合に、動画広告を表示します。
    if(MaioPlugin::canShow()){
        MaioPlugin::show();
    }
}

// 広告表示完了時に呼び出す仮想関数を実装します。
// これによって、プラグインからのイベント通知を取得することが可能になります。
// 本メソッドは、ユーザが動画を見終わった直後に呼び出されます。  
// skipped が false であれば最後まで動画が再生された事を示しますので、  
// その際にユーザに報酬を付与する事が可能になります。  
void HelloWorld::onFinishedAd(const char *zoneId,
                              const int playtime,
                              const bool skipped,
                              const char *rewardParam ) {
    
}

// ... 略 ...

```

# 2. 各種イベントを受け取る

アプリにイベントリスナーを実装することで、 プラグインからのイベント通知を取得することが可能になります。
イベントリスナーの設定方法に関しては、「1.1 コードの実装例」をご参照ください。

* 広告表示準備完了時に呼ばれるメソッド

```cpp
/**
  * 全てのゾーン（広告スポット）の広告表示準備が完了した際に呼ばれます。
  */
void onInitialized() {
    // 広告表示準備完了時の処理
};
```

* 広告配信可能状態の変更時に呼ばれるメソッド

```cpp
/**
  * 広告の配信可能状態が変更された際に呼ばれます。
  *
  * \param char* zoneId   広告の配信可能状態が変更されたゾーンの識別子
  * \param bool  newValue 変更後のゾーンの状態 ※YESの場合配信可能
  */
void onChangedCanShow( const char *zoneId, const bool newValue ) {
    // 変更時の処理
}
```

* 動画広告再生直前に呼ばれるメソッド

```cpp
/**
  * 動画が再生される直前に呼ばれます。  
  * 最初の再生開始の直前にのみ呼びだされ、リプレイ再生の直前には呼ばれません。
  *
  * \param char* zoneId 広告が表示されるゾーンの識別子
  */
void onStartAd( const char *zoneId ) {
    // 再生直前に呼ばれる処理
}
```

* 広告再生終了時に呼ばれるメソッド

```cpp
/**
  * 広告の再生が終了したら呼ばれます。
  * 最初の再生終了時にのみ呼ばれ、リプレイ終了時には呼ばれません。
  *
  * \param char* zoneId       広告を表示したゾーンの識別子
  * \param int   playtime     動画の再生時間（秒）
  * \param bool  skipped      動画がスキップされているかどうか。されていたらYES,それ以外ではNO
  * \param char* rewardParam  ゾーン（広告枠）の広告タイプがリワード型に設定されている場合、
  *                           予め管理画面にて設定してある任意の文字列パラメータが渡されます。
  *                           それ以外の場合はnilが渡されます。
  *                           * 現在Androidでは実装されていないため、
  *                             Androidでは必ず 0 が渡されます。
  */
void onFinishedAd(const char *zoneId,
                  const int playtime,
                  const bool skipped,
                  const char *rewardParam ) {
    
}
```

* 広告がクリックされた際に呼ばれるメソッド

```cpp
/**
  * 広告がクリックされ、AppStoreや外部リンクへ遷移した際に呼ばれます。
  *
  * \param char* zoneId 広告がクリックされたゾーンの識別子
  */
void onClickedAd( const char *zoneId ) {
    // 広告がクリックされた際に呼び出される処理
}
```

* 広告が閉じられた際に呼ばれるメソッド

```cpp
/**
  *  広告が閉じられた際に呼び出されます。
  *
  * \param char* zoneId 広告が閉じられたゾーンの識別子
  */
void onClosedAd( const char *zoneId ) {
    // 広告が閉じた際に呼び出される処理
}
```

* エラー時に呼ばれるメソッド

```cpp
/**
  *  エラーが発生した際に呼び出されます。
  *
  *  \param char*             zoneId  NSString エラーに関連するゾーンの識別子
  *  \param maio::FailReason  reason  エラーの理由を示す列挙値
  */
void onFailed( const char *zoneId, const FailReason reason ) {
    // 広告の取得時にエラーが発生した際に呼び出される処理
}
```