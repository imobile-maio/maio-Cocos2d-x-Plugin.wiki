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
    * MaioPlugin.mm 
        - iOS向けのMaioプラグインの実装ファイルです。
    * MaioPluginHelper.m
        - frameworkのインポートをModuleによって行う為のファイルです。

1. `SampleProject/proj.ios_mac/SampleProject.xcodeproj`を開きます。

1. プラグインをプロジェクトに反映します。
    * 以下のファイルをプロジェクトに追加します。
        * `SampleProject/Classes/MaioPlugin.h`
        * `SampleProject/Classes/MaioPlugin.mm`
        * `SampleProject/Classes/MaioPluginHelper.m`

1. `Build Settings > Enable Modules(C and Objective-C)` を`YES`に変更します。

# 3. maio SDK の導入

1. `SampleProject/proj.ios_mac/SampleProject.xcodeproj`を開きます。

1. maio SDKを導入します。
    * Frameworksのグループに以下のファイルを追加してください。
        - Maio.framework
    * 詳しい導入方法は [maio-iOS-SDK/Get Started/1.2 SDKをプロジェクトに追加する](https://github.com/imobile-maio/maio-iOS-SDK/wiki/Get-Started#12-sdk-%E3%82%92%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AB%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B) をご参照ください。

1. プロジェクトの Build Settings を開き、Enable Modules を YES に変更してください。

# 4. 広告の表示
[https://github.com/imobile-maio/maio-iOS-SDK/wiki/Get-Started](https://github.com/imobile-maio/maio-iOS-SDK/wiki/Get-Started)