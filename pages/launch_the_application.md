# Git からプロジェクトをクローンする

Android Studio を起動し、トップウィンドウを表示させます。

![Android Studio トップ画面](https://github.com/TsutomuNakamura/WeatherForecasterDoroid/wiki/img/SetupNewAndroidStudio/SetupAndroidStudio_0000.png)

トップ画面の`VCS(Check out project from Version Control) -> Git` を選択します。

![Android Studio トップ画面](https://github.com/TsutomuNakamura/WeatherForecasterDoroid/wiki/img/SetupNewAndroidStudio/SetupAndroidStudio_0001.png)

Clone Repository 画面へ遷移したら、`Git Repository URL:` に下記URL を入力し`Clone` ボタンを押下します。

```text:リポジトリURL
https://github.com/TsutomuNakamura/WeatherForecasterDoroid.git
```

![リポジトリのClone](https://github.com/TsutomuNakamura/WeatherForecasterDoroid/wiki/img/SetupNewAndroidStudio/SetupAndroidStudio_0002.png)

リポジトリのClone が完了すると、プロジェクトを開くかどうか聞かれるので、`Yes` を押下します。

![Confirm Open](https://github.com/TsutomuNakamura/WeatherForecasterDoroid/wiki/img/SetupNewAndroidStudio/SetupAndroidStudio_0003.png)

Android Studio のワークベンチ画面が開くと、下記警告が出ることがあります。
今回使用するサンプルコードが古いもので、Gradle に対応できていないので、この警告は無視するようにしてください。

![Warning for Gradle](https://github.com/TsutomuNakamura/WeatherForecasterDoroid/wiki/img/SetupNewAndroidStudio/SetupAndroidStudio_0004.png)

ソースコードのエクスプローラを開くには、Android Studio 上部のプロジェクト名`WeatherForecasterDoroid` の文字部分をダブルクリックしてください。

![エクスプローラを開く](https://github.com/TsutomuNakamura/WeatherForecasterDoroid/wiki/img/SetupNewAndroidStudio/SetupAndroidStudio_0005.png)

すると、下記イメージのようにエクスプローラが開きます。

![エクスプローラ](https://github.com/TsutomuNakamura/WeatherForecasterDoroid/wiki/img/SetupNewAndroidStudio/SetupAndroidStudio_0006.png)


# サンプルコードを実行する

エクスプローラ上のプロジェクト名を右クリックし、`Run -> All Tests` を選択します。

![Run](https://github.com/TsutomuNakamura/WeatherForecasterDoroid/wiki/img/SetupNewAndroidStudio/SetupAndroidStudio_0007.png)

しばらくすると、自動的にAndroid エミュレータが起動し、Android のトップスクリーンが表示されます。

![起動中](https://github.com/TsutomuNakamura/WeatherForecasterDoroid/wiki/img/SetupNewAndroidStudio/SetupAndroidStudio_0008.png)

![Top スクリーン](https://github.com/TsutomuNakamura/WeatherForecasterDoroid/wiki/img/SetupNewAndroidStudio/SetupAndroidStudio_0009.png)

トップスクリーンが表示されたら、ロックを解除し、

![Top スクリーン](https://github.com/TsutomuNakamura/WeatherForecasterDoroid/wiki/img/SetupNewAndroidStudio/SetupAndroidStudio_0009_02.png)

ボタンを押下し、メインメニューを表示させます。
メインメニュー上部の`WIDGETS` を押下し、右方向にページをワイプしていきます。

![WIDGETS ボタン押下](https://github.com/TsutomuNakamura/WeatherForecasterDoroid/wiki/img/SetupNewAndroidStudio/SetupAndroidStudio_0010.png)

すると、本アプリのアイコンである気象予報士ドロイド君のアイコンが表示されるので、それをタップしてトップスクリーンにドロップします。

![気象予報士ドロイド君の起動](https://github.com/TsutomuNakamura/WeatherForecasterDoroid/wiki/img/SetupNewAndroidStudio/SetupAndroidStudio_0011.png)

![ウィジェット表示](https://github.com/TsutomuNakamura/WeatherForecasterDoroid/wiki/img/SetupNewAndroidStudio/SetupAndroidStudio_0012.png)

以上で、本アプリの起動手順は終了です。
