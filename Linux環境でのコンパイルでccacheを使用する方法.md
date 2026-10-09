# 概要

[ccache](https://ccache.dev/) は、コンパイラの出力をキャッシュしておき、同じ内容のコンパイルをキャッシュから取り出して済ませるツールである（[Wikipedia の ccache のページ](https://ja.wikipedia.org/wiki/Ccache)）。
変愚蛮怒のフルビルドには数分かかるが、ccache が効いていれば、同じ内容の再ビルドは数秒で終わる。

以下は、使う CPU のスレッド数を変えてフルビルド（`make clean` の後の `make -j<スレッド数>`）にかかった時間を計測した例である。

| スレッド数（コア数） | ccache なし | ccache がヒットした場合 |
| :------------------- | ----------: | ----------------------: |
| 32（16 コア）        |     59.5 秒 |                  4.8 秒 |
| 16（8 コア）         |     94.6 秒 |                       — |
| 8（4 コア）          |    140.5 秒 |                       — |
| 4（2 コア）          |    224.2 秒 |                  5.9 秒 |
| 2（1 コア）          |    410.9 秒 |                  7.8 秒 |

計測環境は AMD Ryzen AI MAX+ 395（16 コア 32 スレッド）、Ubuntu 24.04（WSL2、使えるメモリは 31GB）、GCC 13。
スレッド数は `taskset` で使う CPU を制限して変えた（同じ CPU なので、1 コアあたりの性能は最近の高性能な CPU のものである）。
フルビルドの時間は CPU の性能とコア数によって大きく変わり、コア数の少ないマシンや古いマシンでは 10 分以上かかることもある。
一方、ccache がヒットした場合はコンパイルをほとんど行わないため、コア数が少なくても数秒〜十数秒で終わる。

特に次のような場面で効果が大きい。

- `make clean` の後や、`configure` をやり直した後のビルド
- 日本語版と英語版（`--disable-japanese`）を行き来するビルド
- ブランチを切り替えて戻ったときのビルド

ビルドの手順そのものは [Ubuntu Linux でソースコードからビルドして実行する](Ubuntu-Linux-でソースコードからビルドして実行する) を参照。

# インストール

大抵のディストリビューションでパッケージが用意されている。Ubuntu なら APT でインストールする。

```sh
sudo apt install ccache
```

このページの手順は ccache 4.9.1（Ubuntu 24.04 LTS）で確認している。

# 設定（必須）

変愚蛮怒はプリコンパイル済みヘッダ（PCH）を使ってビルドするため、ccache に PCH 用の設定が必要である。
**この設定をしないと、すべてのコンパイルが「キャッシュできない」と判定され、ccache が全く効かない。**

以下のコマンドで設定する。設定は ccache の設定ファイルに書き込まれる。

```sh
ccache --set-config=sloppiness=pch_defines,time_macros,include_file_mtime,include_file_ctime
ccache --set-config=pch_external_checksum=true
```

設定ファイルを直接編集する場合は、以下の 2 行を追記する。

```ini
sloppiness = pch_defines,time_macros,include_file_mtime,include_file_ctime
pch_external_checksum = true
```

設定ファイルの場所は、`~/.ccache` ディレクトリがあれば `~/.ccache/ccache.conf`、なければ `~/.config/ccache/ccache.conf` である。
`ccache -p` を実行すると、現在の設定と、それぞれの値がどのファイルから読み込まれたかを確認できる。

各設定の意味は以下のとおり。

| 設定                                                 | 意味                                                                                                                                                         |
| :--------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sloppiness = pch_defines`                           | PCH を使うと、ccache はソースコード中の `#define` の変化を検出できない。それを許容する（PCH を使うのに必須）                                                 |
| `sloppiness = time_macros`                           | PCH を使うと、ccache は `__DATE__` や `__TIME__` が使われているかを検出できない。それを無視する（PCH を使うのに必須）                                        |
| `sloppiness = include_file_mtime,include_file_ctime` | コンパイルの開始後に更新されたファイルがあってもキャッシュする（作った直後の PCH を使うコンパイルで必要）                                                    |
| `pch_external_checksum = true`                       | PCH の中身そのものではなく、ビルド時に作るチェックサムのファイル（`stdafx.h.gch.sum`）で PCH を識別する。PCH は 170MB ほどあるので、ハッシュの計算が速くなる |

> [!NOTE]
> これは CI（`.github/workflows/build-with-autotools.yml`）で使っている設定と同じである。

## キャッシュの容量

キャッシュの上限は既定で 5GB である。1 回のビルドで生成されるオブジェクトは非圧縮で 1.3GB ほどあるので（キャッシュには圧縮して保存される）、
日本語版と英語版、GCC と clang などの複数の構成を行き来する場合は、上限を増やしておくとキャッシュが追い出されにくい。

```sh
ccache --set-config=max_size=20G
```

# 使い方

`configure` を実行するときに、環境変数 `CXX` でコンパイラの前に `ccache` を付ける。

```sh
CXX="ccache g++" ./configure
make -j$(nproc)
```

`CXX` の値は `configure` の実行時に `src/Makefile` に書き込まれる。そのため、以下の点に注意する。

- **後から `make` に `CXX` を渡しても効かない。** 必ず `configure` に渡す。
- `--disable-japanese` を付け外しするときなど、**`configure` を実行し直すたびに `CXX` の指定が必要**になる。付け忘れると、それ以降のビルドでは ccache が使われない。

ccache が使われているかは、以下のコマンドで確認できる。

```sh
grep '^CXX = ' src/Makefile
# CXX = ccache g++ -std=c++20 のように ccache が含まれていればよい
```

## 効果を確かめる

統計を 0 にしてから再ビルドし、キャッシュのヒット率を見る。

```sh
ccache -z                  # 統計を 0 にする
make clean
make -j$(nproc)
ccache -s                  # 統計を表示する
```

一度ビルドした後であれば、`Hits` がほぼ 100% になり、ビルドが[上の表](#概要)のように数秒〜十数秒で終わるはずである。

# 複数のワークツリーでキャッシュを共有する（開発者向け）

`git worktree` などで、同じリポジトリを複数のディレクトリにチェックアウトして並行して作業する場合の設定である。
1 つのディレクトリでしかビルドしない場合は不要。

## 問題

デバッグ情報を付けてビルドする（`CXXFLAGS` に `-g` が含まれる。`configure` の既定は `-g -O2`）と、
ccache はカレントディレクトリをキャッシュのキーに含める。デバッグ情報にソースのパスが埋め込まれるためである。
そのため、`CXX="ccache g++"` だけでは、パスの違う別のワークツリーでは**キャッシュが一切ヒットしない**（実測で 0%）。

## 設定

ワークツリーのトップディレクトリで、以下のように `configure` を実行する。

```sh
CXX="ccache base_dir=$PWD g++" CXXFLAGS="-g -O2 -fdebug-prefix-map=$PWD=." ./configure
```

- `base_dir=$PWD`: `base_dir` 以下の絶対パスを相対パスに書き換えてから、キャッシュのキーを計算させる。
- `-fdebug-prefix-map=$PWD=.`: デバッグ情報に埋め込むパスを `./src/...` のような相対パスにする。

この 2 つがそろうと、カレントディレクトリがキャッシュのキーから外れ、別のワークツリーでもキャッシュがヒットするようになる（実測で 100%）。
`$PWD` はそれぞれのワークツリーのトップを指すので、どのワークツリーでも同じコマンドで実行できる。
デバッグ情報のパスは相対パスになるが、gdb でソースを表示できる。

> [!NOTE]
> `ccache base_dir=… g++` のように、ccache の設定をコマンドラインで `KEY=VALUE` の形で渡す書き方は、ccache 4.8 以降で使える。
> 設定ファイルや環境変数を使わないので、環境変数を引き継がないシェルや IDE からビルドしても効く。

`CXXFLAGS` を変えてビルドする場合（AddressSanitizer を使う場合など）も、`-g` を付けるなら `-fdebug-prefix-map=$PWD=.` を残すこと。

```sh
CXX="ccache base_dir=$PWD g++" CXXFLAGS="-g -O1 -fsanitize=address -fno-omit-frame-pointer -fdebug-prefix-map=$PWD=." ./configure
```

> [!TIP]
> 設定ファイルで `hash_dir = false` としてもヒットするようになるが、キャッシュを作ったワークツリーの絶対パスがデバッグ情報に残る。
> そのワークツリーを削除すると gdb がソースを見つけられなくなるので、上の方法を勧める。

# うまく効かないとき

| 症状                                      | 確認すること                                                                                                       |
| :---------------------------------------- | :----------------------------------------------------------------------------------------------------------------- |
| `ccache -s` で `Uncacheable` ばかり増える | PCH 用の設定がされているか（`ccache -p \| grep -E 'sloppiness\|pch_external_checksum'`）                           |
| `ccache -s` の統計が全く増えない          | ccache が使われているか（`grep '^CXX = ' src/Makefile`）。`configure` のやり直しで `CXX` を付け忘れていないか      |
| 別のディレクトリのビルドでヒットしない    | [複数のワークツリーでキャッシュを共有する](#複数のワークツリーでキャッシュを共有する開発者向け) の設定をしているか |
| 以前はヒットしていたのにしなくなった      | キャッシュの上限を超えて古いキャッシュが消えていないか（`ccache -s` の `Cache size`）                              |

> [!NOTE]
> `CCACHE_DIR` 環境変数でキャッシュの場所を変えると、ccache は設定ファイルも `$CCACHE_DIR/ccache.conf` から読むようになり、PCH 用の設定が外れる。
> その場合は `CCACHE_CONFIGPATH` で設定ファイルを指定するか、`$CCACHE_DIR/ccache.conf` にも同じ設定を書く。
> キャッシュの場所を変えたいだけなら、設定ファイルに `cache_dir = <ディレクトリ>` と書く方が簡単である。

> [!NOTE]
> `--enable-lto` を付けてビルドする場合、ccache が効くのは各ファイルのコンパイルまでである。
> リンク時の最適化はキャッシュされないので、キャッシュがヒットしてもリンクに時間がかかる。
