# ccacheとは

[Wikipediaのccacheのページ](https://ja.wikipedia.org/wiki/Ccache)

要するに2回目以降のコンパイルが劇的に速くなる。

## インストール

大抵のディストリビューションでパッケージが用意されている。Ubuntuならaptでインストールする。

```sh
apt install ccache
```

## 必要な設定

変愚蛮怒のコンパイルにはプリコンパイル済みヘッダを使用するので、それに関する設定をしなければならない。
~/.ccache/ccache.conf に、以下の設定を追記する。

```
sloppiness = pch_defines,time_macros,include_file_mtime,include_file_ctime
pch_external_checksum = true
```

## 使用方法

configure時に、環境変数CXXに追加することで、ccacheを使うことを教えてやる。

```sh
env CXX="ccache g++" ./configure
```

これでmakeすると、ccacheがキャッシュを生成しながらコンパイルが進む。
一度ビルドが完了したあと、リビルドしてみてほしい。

```sh
make clean; make
```

一瞬でコンパイルが終了するはずである。