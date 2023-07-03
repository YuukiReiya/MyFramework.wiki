[VContainer入門](https://qiita.com/sakano/items/b91e01f7fc0a946090ac)

# Install - 導入

<details><summary>導入</summary>


[こちら](https://vcontainer.hadashikick.jp/ja/getting-started/installation)を参考にしたところインストールする方法は３つ。<br>
・UPMを使う。<br>
・OpenUPMを使う。<br>
・`.unitypacakge`を落としてくる。

VContainerのGitリポジトリは[こちら](https://github.com/hadashiA/VContainer)

OpenUPMはupmパッケージを入れないといけない点で面倒なのでUPMを使ったmanifest記載が楽そう。

## UPM

1. `プロジェクトの Packages/manifest.json` ファイルを開く。<br>
2. "dependencies": { 行の下に以下を追記。<br>
**Packages/manifest.json**
```rb
"jp.hadashikick.vcontainer": "https://github.com/hadashiA/VContainer.git?path=VContainer/Assets/VContainer#1.13.2",
```
※2023/07/01 現在の最新版が1.13.2。末尾のは数値はバージョンを表しているらしいのでUnityバージョンに合わせる。

3. Unityでプロジェクトをリフレッシュすると、UPMがパッケージをインストールしてくれます。

## OpenUPM

1. VContainerのパッケージは [openupm registry](https://openupm.com/) でも提供されています。 <br>
OpenUPMを使うには [openupm-cli](https://github.com/openupm/openupm-cli) コマンドラインツールを使用するのがおすすめです。
2. プロジェクトのディレクトリで以下のコマンドを実行すると、VContainerのパッケージを追加することができます。

```rb
$openupm add jp.hadashikick.vcontainer
```

## .unitypackage

[Releases](https://github.com/hadashiA/VContainer/releases) ページから .unitypackage をダウンロードして開きます。

</details>

# 使い方

