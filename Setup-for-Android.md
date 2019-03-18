# 1. Cocos2d-x プロジェクトの作成

Cocos2d-xは予め導入済みであることを前提としています。

* 以下のコマンドを実行してください。
    * `cocos new SampleProject -p (1.) -l cpp -d (2.)`
        1. バンドルIDを指定してください。
        1. 出力先のフォルダを指定してください。

以下、Cocos2d-xプロジェクトを`SampleProject`とします。

# 2. プラグインの導入

1. `SampleProject/Classes`フォルダに以下３つのファイルをコピーします。
    * MaioPlugin.h
        - Maioプラグインのヘッダファイルです。
    * MaioPlugin.cpp
        - Android向けのMaioプラグインの実装ファイルです。
1. `SampleProject/proj.android-studio/app/src`に以下のフォルダをコピーします
    * `jp/maio/sdk/plugin/cocos/android/MaioPlugin.java`
        - Android向けのMaioプラグインのネイティブファイルです。`jp`フォルダごとコピーしてください。

# 3. Android Studioの設定

1. プラグインをプロジェクトに反映します。

    ### cocos2d-x 3.17 以上の場合

    #### ndk-build の場合

    * `SampleProject/proj.android-studio/gradle.properties`をテキストエディタなどで開き、`PROP_BUILD_TYPE=cmake` を `PROP_BUILD_TYPE=ndk-build` に変更します。

    * `SampleProject/proj.android-studio/app/jni/Android.mk`をテキストエディタなどで開き、以下の箇所を編集します。
        ```mk
        LOCAL_SRC_FILES := $(LOCAL_PATH)/hellocpp/main.cpp \
                        $(LOCAL_PATH)/../../../Classes/AppDelegate.cpp \
                        $(LOCAL_PATH)/../../../Classes/HelloWorldScene.cpp \
                        # 以下を追加
                        $(LOCAL_PATH)/../../../Classes/MaioPlugin.cpp
        ```
    #### cmake の場合

    * `SampleProject/CMakeLists.txt`をテキストエディタなどで開き、以下の箇所を編集します。

        ```mk
        if(ANDROID)
         # change APP_NAME to the share library name for Android, it's value depend on AndroidManifest.xml
         set(APP_NAME MyGame)
         list(APPEND GAME_SOURCE
              proj.android/app/jni/hellocpp/main.cpp
              )
         # 以下を追加
         list(APPEND GAME_SOURCE
             Classes/MaioPlugin.cpp
             )
         list(APPEND GAME_HEADER
             Classes/MaioPlugin.h
             )
        ```
    ### cocos2d-x 3.17 未満の場合

    * `SampleProject/proj.android-studio/app/jni/Android.mk`をテキストエディタなどで開き、以下の箇所を編集します。
        ```mk
        LOCAL_SRC_FILES := hellocpp/main.cpp \
                        ../../../Classes/AppDelegate.cpp \
                        ../../../Classes/HelloWorldScene.cpp \
                        # 以下を追加
                        ../../../Classes/MaioPlugin.cpp
        ```
2. プロジェクトをAndroid Studioで開きます。
    * Android Studioを起動します。
    * `Open an existing Android Studio project`を選択します。
    * `SampleProject/proj.android-studio`を選択し、OKを押します。

3. Maio Android SDKを導入します。

    [maio-Android-SDK/Project Setup Android Studio](https://github.com/imobile-maio/maio-Android-SDK/wiki/Project-Setup---Android-Studio#2-google-play-services%E3%81%AE%E5%B0%8E%E5%85%A5)

    * `SampleProject/proj.android-studio/app/libs`に`maio.jar`をコピーします。

    * `SampleProject/app/build.gradle`に**Google Play Services**の設定を追加します。(既に存在する場合、追加する必要はありません)

        ```gradle
        dependencies {
            implementation fileTree(include: ['*.jar'], dir: 'libs')
            implementation 'com.google.android.gms:play-services-ads-identifier:+'
            ...
        }
        ```
    * Android Manifestの`Application`タグの下に以下を追加します。   
        ```xml
        <activity  
                  android:name="jp.maio.sdk.android.AdFullscreenActivity"  
                  android:configChanges="orientation|screenLayout|screenSize"  
                  android:hardwareAccelerated="true"  
                  android:theme="@android:style/Theme.NoTitleBar.Fullscreen" >  
        </activity>
        <activity            
                  android:name="jp.maio.sdk.android.HtmlBasedAdActivity"            
                  android:configChanges="keyboardHidden|orientation|screenSize"            
                  android:theme="@android:style/Theme.NoTitleBar.Fullscreen" >
        </activity>
        ```

    ### Android 4.4以下に対応する場合

    Android 4.4以下に対応する場合、AndroidがgradleのmultidexEnabledに対応していない為、別途実装が必要になります。
    
    Android 5以上にのみ対応する場合、以下のステップは飛ばしていただいて構いません。

    1. `Application`クラスを継承したクラスを作成します。
        * Applicationクラスを継承したクラスが既にある場合、以下のコードを追加してください。
            ```java
            @Override
            protected void attachBaseContext(Context base) {
                super.attachBaseContext(base);
                MultiDex.install(this);
            }
            ```

        * Applicationを継承しているクラスがない場合、`SampleProject/proj.anrdoid-studio/app/src/org/cocos2dx/cpp`フォルダ下に以下の内容のクラスを作成してください。

            ```java
            package org.cocos2dx.cpp;

            import android.app.Application;
            import android.content.Context;
            import android.support.multidex.MultiDex;

            public class BaseApplication extends Application {
                @Override
                protected void attachBaseContext(Context base) {
                    super.attachBaseContext(base);
                    MultiDex.install(this);
                }
            }
            ```
            - クラス名は`BaseApplication`以外でも構いません。
            - パッケージ名は導入方法によって異なる場合がございます。

    2. `AndroidManifest.xml`の`<application>`タグを以下のように修正します。

        ```xml
            ...
            <application
                android:name="org.cocos2dx.cpp.BaseApplication"
                ...>
                ...
            ...
        ```
        - `BaseApplication`は作成したApplicationを継承したクラス名を記述してください。

        #### Cannot resolve symbol 'Multidex' と表示される場合

        * `build.gradle`に以下を追加してください。
            ```gradle
            dependencies {
                ...
                implementation 'com.android.support:multidex:+'
            }
            ```

# 4. 広告の表示
[https://github.com/imobile-maio/maio-iOS-SDK/wiki/Get-Started](https://github.com/imobile-maio/maio-iOS-SDK/wiki/Get-Started)

# 5. ビルド方法

Android のビルドは Android Studio から直接実行できない為、以下にビルド方法を記載します。

1. ターミナルを立ち上げます。
1. 以下のコマンドでSampleProjectのフォルダへ移動します。
    * `cd {SampleProjectのパス}`
1. 以下のコマンドでビルドを実行します
    * `cocos compile -p android --android-studio`
1. ビルド完了後、Android Studio上で実行することで、実機またはシミュレータでアプリケーションの確認ができます。