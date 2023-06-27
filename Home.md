#  Project Wiki

## Setting<設定>

**プロジェクトセットアップ**

[[手順](https://github.com/YuukiReiya/Template-OnlineProject/pull/1)]
1. [Driveリンク](https://drive.google.com/file/d/1SXvE9SQQ4x3nTq0ITYzdfc0ekbXUGWgs/view)から`ProjectSetting.zip`をDL。<br>
2. `Template-OnlineProject\Setup\`に配置。<br>
3. `ProjectSetting.bat`を叩く。<br>

**Unity Editorで再生したときに"Hold on..."のポップアップが出る問題**
<br>[こっち](https://github.com/YuukiReiya/Template-OnlineProject/wiki/%E5%82%99%E5%BF%98%E9%8C%B2)

**Macのssh設定**

〜MacでGit(PrivateRepository)を使えるようになるまで〜
https://qiita.com/unsoluble_sugar/items/14bea376d8e6fce82eb3

**.gitconfig**

<details><summary>Config</summary>

```md
[alias]
	co = checkout
	st = status -uall
	ft = fetch
	emptycommit = commit --allow-empty
	br = branch
	log1 = log --oneline
	onelog = log --oneline
	onelinelog = log --oneline
	cp = cherry-pick
	prevcommit = commit --no-edit --amend
	skipwork = update-index --skip-worktree
	unskipwork = update-index --no-skip-worktree
	swst = ls-files -v
[color]
	ui = true
[core]
	autoCRLF = false
```

</details>

**UML図**

vscodeでUML図を書く。
[PlantUMLのMac導入。](https://toronavi.com/mac-vscod-pu)

## Reference<参考>

**Editor拡張**
<br>[エディター拡張チートシート](https://zenn.dev/kumas/books/325ed71592f6f5/viewer/6e20d4)

## Resources<素材>

**Scripts**
* [FancyScrollView](https://setchi.hatenablog.com/entry/2017/02/26/150316)(Github:https://github.com/setchi/FancyScrollView)
```
<ライセンス>
MIT
```

**Sounds**


**Images**

* [空想曲線](https://kopacurve.blog.fc2.com/)<br>
ADVゲームUI画像
```
<利用規約>
クレジット表記【必須】

サイト｜空想曲線
ＵＲＬ｜https://kopacurve.blog.fc2.com/
```