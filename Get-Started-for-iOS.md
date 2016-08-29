## 1. Xcode による SDK の設定

#### Maio.framework , CocosPlugin の導入

予め Cocos2d-x のプロジェクトを作成し、 Xcode 上で開いているものとします。

1. maio-Cocos2dx-Plugin の zip ファイルを展開します。  
![zipファイル展開後](https://github.com/imobile-maio/maio-Cocos2d-x-Plugin/blob/wiki/image01.png)  
1. 展開したフォルダの Plugin フォルダにある 「Maio.framework」 を Frameworks フォルダにドラッグ＆ドロップします。  
1. ダイアログが表示されるので、 "Destination: Copy items if needed" にチェックを入れ、 Finish をクリックします。  
1. 「MaioPlugin.h」 「MaioPlugin.mm」 を Classes フォルダにドラッグ＆ドロップします。  
1. 同様に "Destination: Copy items if needed" にチェックを入れ、 Finish をクリックします。  
![追加されたファイル](https://github.com/imobile-maio/maio-Cocos2d-x-Plugin/blob/wiki/image2.png)
1. プロジェクト名 -> General の順に進み、 Linked Frameworks and Libraries に以下のフレームワークを追加します。
  - AdSupport.framework
  - MobileCoreServices.framework
  - CoreMedia.framework
  - SystemConfiguration.framework

## 2. コードの実装

#### 2.1 イベントリスナーの実装

※イベントを受け取る必要のない場合はこの実装を行う必要はありません。

1. Classes フォルダを control を押しながらクリックし、 New File... をクリックします。  
1. C++ File を選択し、 Next をクリックします。  
1. Name 欄に名前を入力し（ここでは SampleMaioListener とします）、 「Also create a header file」 にチェックを入れ Next をクリックします。  
1. Create をクリックします。  
1. 作成したクラスに以下のコードを記述します。

- SampleMaioListener.hpp
```cpp
#ifndef SampleMaioListener_hpp
#define SampleMaioListener_hpp

#include <stdio.h>
#include "MaioPlugin.h"

class SampleMaioListener : public maio::MaioListener {
private:
    // イベントが起きた際に呼び出されるメソッドを宣言します。使用しないメソッドは宣言する必要はありません。
    void onInitialized();
    void onChangedCanShow(const std::string &zoneId, const bool newValue);
    void onStartAd(const std::string &zoneId);
    void onFinishedAd(const std::string &zoneId, const int playtime, const bool skipped, const std::string &rewardParam);
    void onClickedAd(const std::string &zoneId);
    void onClosedAd(const std::string &zoneId);
    void onFailed(const std::string &zoneId, const maio::FailReason reason);
};

#endif /* SampleMaioListener_hpp */
```

- SampleMaioListener.cpp
```cpp
#include "SampleMaioListener.hpp"
#include <iostream>

using maio::MaioPlugin;
using maio::MaioListener;
using maio::FailReason;
using std::cout;
using std::endl;

void SampleMaioListener::onInitialized(){
    // 広告表示準備完了時の処理
    cout << "初期化が完了しました" << endl;
};
void SampleMaioListener::onChangedCanShow(const std::string &zoneId, const bool newValue) {
    // 広告の配信可能状態が変更された際の処理
    cout << "配信可能状態が変更されました" << endl;
};
void SampleMaioListener::onStartAd(const std::string &zoneId) {
    // 広告が再生開始された際の処理
    cout << "再生開始しました" << endl;
};
void SampleMaioListener::onFinishedAd(const std::string &zoneId, const int playtime, const bool skipped, const std::string &rewardParam){
    // 広告の再生が完了した際の処理
    cout << "再生終了しました Playtime: " << playtime << "sec Skipped: " << skipped << endl;
};
void SampleMaioListener::onClickedAd(const std::string &zoneId){
    // 広告がクリックされた際の処理
    cout << "ストア遷移しました" << endl;
};
void SampleMaioListener::onClosedAd(const std::string &zoneId){
    // エンドカードが閉じられた際の処理
    cout <<"エンドカードが閉じられました" << endl;
};
void SampleMaioListener::onFailed(const std::string &zoneId, const FailReason reason){
    // エラーが発生した際の処理
    cout << "エラーが発生しました FailReason: " << (int)reason << endl;
};
```

#### 2.2 広告の表示

ここでは HelloWorldScene にボタンを配置し、タップされた際に動画を再生する実装を行います。  
ラベル・ロゴを表示するコードは削除し、再生ボタンを設置しております。

- AppDelegate.h
```cpp
#ifndef  _APP_DELEGATE_H_
#define  _APP_DELEGATE_H_

#include "cocos2d.h"
// MaioPluginとSampleMaioListenerのヘッダを読み込み
#include "MaioPlugin.h"
#include "SampleMaioListener.hpp"

// 省略

class AppDelegate : private cocos2d::Application
{
public:
    // 省略
private:
    // listenerを宣言
    maio::MaioListener *listener;
};
```

- AppDelegate.cpp
```cpp
#include "AppDelegate.h"
#include "HelloWorldScene.h"
#include <iostream>

using maio::MaioPlugin;
using maio::MaioListener;
using maio::FailReason;

// 省略

AppDelegate::~AppDelegate() {
    MaioPlugin::removeListener();
    delete this->listener;
}

bool AppDelegate::applicationDidFinishLaunching() {
    // Maio SDK Version
    std::cout << "Maio SDK Version: " << MaioPlugin::getSdkVersion().c_str() << std::endl;
    // AdTestModeを設定（ストアに提出する際はコメントアウトしてください）
    MaioPlugin::setAdTestMode(true);
    //MaioListenerのインスタンスを作成
    this->listener = new SampleMaioListener();
    // maio SDK の初期化
    MaioPlugin::start("DemoPublisherMedia", this->listener);
    // 省略
}
```

- HelloWorldScene.h
```cpp
#ifndef __HELLOWORLD_SCENE_H__
#define __HELLOWORLD_SCENE_H__

#include "cocos2d.h"

class HelloWorld : public cocos2d::Layer {
    public:
        // 省略

        // ボタンがタップされた際のコールバックを宣言
        void playCallback();
};

#endif // __HELLOWORLD_SCENE_H__
```

- HelloWorldScene.cpp
```cpp
#include "HelloWorldScene.h"
#include "MaioPlugin.h"

using maio::MaioPlugin;
using maio::MaioListener;
using maio::FailReason;

USING_NS_CC;

// 省略

bool HelloWorld::init() {
    // 省略

    // ボタンの作成 
    auto labelBeforeTap = Label::createWithTTF("Play", "fonts/arial.ttf", 24);       
    labelBeforeTap->setOpacity(100);
        
    auto labelAfterTap = Label::createWithTTF("Play", "fonts/arial.ttf", 24);
        
    auto playButton= MenuItemSprite::create(labelBeforeTap, labelAfterTap, CC_CALLBACK_0(HelloWorld::playCallback, this));
    auto playButtonMenu = Menu::create(playButton, NULL);
        
    playButtonMenu->setPosition(Vec2(visibleSize.width/2 + origin.x, visibleSize.height/2 + origin.y));

    this->addChild(playButtonMenu, 0);
}

// ボタンがタップされた際に呼ばれるメソッド
void HelloWorld::playCallback() {
    if(MaioPlugin::canShow()){
        MaioPlugin::show();
    }
}

// 省略
```

実行時に以下のように表示されれば成功です。  
![](https://github.com/imobile-maio/maio-Cocos2d-x-Plugin/blob/wiki/image03.png)