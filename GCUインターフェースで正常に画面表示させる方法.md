## GCUインターフェースで発生する問題

日本語版においてGCUインターフェースを使用すると下記 Issue のように画面表示が乱れることがある。

* [#2142](../../issues/2142)
* [#2143](../../issues/2143)

これはいわゆる Ambiguous Width Character（曖昧な文字幅の文字）に起因する問題であり、対処が難しい。
丁度タイムリーな記事が掲載されていたので下記にリンクを貼っておく。

* [端末の文字幅問題の傾向と対策](https://eng-blog.iij.ad.jp/archives/12576)

例えば変愚蛮怒ではアーティファクトのアイテム名に★や☆が付くようになっているが、この文字が上記の Ambiguous Width Character にあたり、非CJK圏では半角・CJK圏では全角として扱われるためCJK圏での実際のフォント幅と計算が合わず画面が乱れる原因になる。

## 変愚蛮怒での対処策

この問題に対処するためには、下記2点がポイントになる。

* 端末エミュレータの設定で Ambiguous Width Character を全角として扱うように設定する。
* wcwidth()を Ambiguous Width Character に対して実行した時に文字幅2(全角)が返るようにする。これにより curses がただしく文字幅を判断できるようになり、更新が必要な行・列を正しく計算できるようになる。

とはいえ、この2つの対処を行う方法は端末エミュレータや環境によって変わってくるので一筋縄ではいかない。ここでは参考までに、いくつかの環境における対処例を示しておく。

* [wsltty + WSL(Windows Subsytem on Linux) での対処例](#wsltty--wslwindows-subsytem-on-linux-%E3%81%A7%E3%81%AE%E5%AF%BE%E5%87%A6%E4%BE%8B)
* [macos + ターミナル.app での対処例](#macos--%E3%82%BF%E3%83%BC%E3%83%9F%E3%83%8A%E3%83%ABapp-%E3%81%A7%E3%81%AE%E5%AF%BE%E5%87%A6%E4%BE%8B)

WSL(Windows Subsystem on Linux) を端末エミュレータ wsltty を使用して実行している時の対処例を以下に示しておく。

### wsltty + WSL(Windows Subsytem on Linux) での対処例

まず wsltty に Ambiguous Width Character を全角として扱うように設定するには、wsltty のコンフィグファイルを直接編集する必要がある。
コンフィグファイルは `%APPDATA%\wsltty\config` にあるので、それを編集して以下の行を追記する。

```
Charwidth=ambig-wide
```

次に wcwidth() で Ambiguous Width Character が文字幅2を返すようにするため、そのように設定されたUTF-8ロケールを適用する。
設定済みのロケールが以下のページで配布されている。

* [East Asian Ambiguous Widthと絵文字の為の修正ロケール](https://github.com/hamano/locale-eaw)

これを `/usr/share/i18n/charmaps/UTF-8.gz` に上書きし（オリジナルのバックアップは取っておこう）、`sudo locale-gen` を実行して ja_JP.UTF-8 ロケールを作り直す。

以上の作業を行うことで、GCUインターフェースでも正常に画面が表示されるようになる。

![image](https://user-images.githubusercontent.com/1501750/154282650-4db142f8-b248-4b99-ae39-5c2a1a3d44f1.png)

### macos + ターミナル.app での対処例

* 環境設定を開く

* プロファイル から 詳細 を選ぶ

* 言語環境　テキストエンコーディング を Unicode (UTF-8) に設定

* 一番下の ” Unicode 東アジアＡ （曖昧） の文字幅を Ｗ （広） にする ” にチェックを入れる

以上の作業を行うことで、GCUインターフェースでも正常に画面が表示されるようになる。

<img width="779" alt="mac_terminal" src="https://user-images.githubusercontent.com/17109188/154289424-ad8864e8-d073-4dee-94e4-fb2ab298bb8b.png">
