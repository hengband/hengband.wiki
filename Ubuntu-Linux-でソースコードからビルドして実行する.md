# 概要

Ubuntu Linux で変愚蛮怒をソースコードからビルドして実行する方法を記載する。

- Ubuntu 24.04 LTS（g++ 13）で動作を確認している。他の Debian 系ディストリビューションでも、基本的に同じ手順でビルドできるはずである。
- それ以外の Linux ディストリビューションや macOS などの UNIX 系 OS でも、[STEP 1](#step-1-ビルドに必要なパッケージのインストール) と同等のパッケージをインストールすればビルドできると思われる。
- ソースコードは C++20 で書かれているため、C++20 に対応したコンパイラ（g++ 13 以降を推奨）が必要である。

最短の手順は以下のとおり。各手順の詳細は後述する。

```sh
sudo apt install build-essential git automake autoconf pkg-config nkf xfonts-base libx11-dev libncurses-dev libcurl4-openssl-dev
git clone --recursive https://github.com/hengband/hengband.git $HOME/hengband
cd $HOME/hengband
./bootstrap
./configure
make -j$(nproc)
make install
./hengband
```

# 手順

## STEP 1. ビルドに必要なパッケージのインストール

APT でビルドに必要なパッケージをインストールする。

```sh
sudo apt install build-essential git automake autoconf pkg-config nkf xfonts-base libx11-dev libncurses-dev libcurl4-openssl-dev
```

各パッケージの用途は以下のとおり。

| パッケージ                              | 用途                                                                 |
| :-------------------------------------- | :------------------------------------------------------------------- |
| `build-essential`                       | コンパイラ（g++）と make                                             |
| `git`                                   | ソースコードの取得                                                   |
| `automake` `autoconf` `pkg-config`      | `configure` スクリプトの生成と実行                                   |
| `nkf`                                   | 日本語版のビルドで、ソースコードの文字コード変換に使う（※）         |
| `libx11-dev`                            | X11 版（ウィンドウで表示する版）                                     |
| `xfonts-base`                           | X11 版で使うビットマップフォント                                     |
| `libncurses-dev`                        | GCU 版（端末内で表示する版）                                         |
| `libcurl4-openssl-dev`                  | スコアサーバへの送信などのネットワーク機能                           |

※ g++ のようにコンパイラ自身が EUC-JP への変換に対応していれば使われないが、入れておいて損はない。

TrueType フォントを使う場合は、さらに [TrueType フォント対応](#truetype-フォント対応) の手順で追加のパッケージをインストールする。

## STEP 2. ソースコードの取得

Git で公式リポジトリをクローンする。以下はホームディレクトリ直下の `hengband` ディレクトリにクローンする例。

```sh
git clone --recursive https://github.com/hengband/hengband.git $HOME/hengband
```

`--recursive` を付けると、サブモジュール（`lib/xtra`: 効果音・BGM・タイル画像）も一緒に取得される。
付け忘れた場合は、クローンしたディレクトリで以下を実行すれば後から取得できる。

```sh
git submodule update --init --recursive
```

## STEP 3. ビルド

ここでは、ユーザのホームディレクトリ内で変愚蛮怒を実行するためのビルド方法を示す。
`/usr/local/games` などのシステムディレクトリへのインストールは、`configure` のオプションや
ユーザ・権限の設定が必要で煩雑なため割愛する。

以下のコマンドはすべて、クローンしたディレクトリ（`$HOME/hengband`）で実行する。

1. `bootstrap` を実行して `configure` スクリプトを生成する。

   ```sh
   ./bootstrap
   ```

2. `configure` を実行する。

   ```sh
   ./configure
   ```

   主なオプションは以下のとおり（`./configure --help` で一覧を確認できる）。

   | オプション           | 説明                                                                                  |
   | :------------------- | :------------------------------------------------------------------------------------ |
   | `--disable-japanese` | 英語版をビルドする                                                                    |
   | `--disable-xft`      | TrueType フォントを使わない（[後述](#truetype-フォント対応)）                         |
   | `--disable-net`      | ネットワーク機能を無効にする（`libcurl4-openssl-dev` が不要になる）                   |
   | `--enable-lto`       | リンク時の最適化を行い、ゲームの動作を速くする（[後述](#lto-を有効にしてビルドする)） |

3. `make` を実行する。

   ```sh
   make -j$(nproc)
   ```

   `-j$(nproc)` は CPU のコア数だけ並列にコンパイルする指定で、ビルドが大幅に速くなる。
   完了すると `src` ディレクトリに実行ファイル `hengband` が生成される。

4. `make install` を実行する。

   ```sh
   make install
   ```

   `src/hengband` がクローンしたディレクトリの直下にコピーされる。

> [!TIP]
> ソースコードを更新して何度もビルドし直す場合は、ccache を使うと 2 回目以降のビルドが大幅に速くなる。
> 設定方法は [Linux環境でのコンパイルでccacheを使用する方法](Linux環境でのコンパイルでccacheを使用する方法) を参照。

## STEP 4. ゲームの起動

クローンしたディレクトリで `hengband` を実行するとゲームが起動する。

```sh
./hengband
```

- X11 が使える環境（デスクトップ環境や WSLg など）では X11 版が起動する。
- X11 が使えない環境（SSH 接続先など）では、自動的に GCU（ncurses）版が端末内で起動する。
  X11 が使える環境で GCU 版を使いたい場合は `./hengband -mgcu` とする。
  日本語版の GCU 版では表示が乱れることがあるので、[GCUインターフェースで正常に画面表示させる方法](GCUインターフェースで正常に画面表示させる方法) も参照のこと。

その他のオプションは `./hengband --help` で確認できる。

> [!IMPORTANT]
> ゲームデータ（`lib` ディレクトリ）はカレントディレクトリからの相対パス `./lib/` で探すため、**必ずクローンしたディレクトリで起動すること**。
> 別のディレクトリで起動すると「'lib'ディレクトリが存在しないか壊れているようです。」と表示されて終了する。
> 別のディレクトリから起動したい場合は、環境変数 `ANGBAND_PATH` に `lib` ディレクトリのパスを指定する。
>
> ```sh
> ANGBAND_PATH=$HOME/hengband/lib $HOME/hengband/hengband
> ```

### データの保存先

| データ                                               | 保存先                               |
| :--------------------------------------------------- | :----------------------------------- |
| セーブデータ                                         | クローンしたディレクトリの `lib/save` |
| ユーザ設定（`pref.prf`、自動拾い設定）、記録ファイル | `~/.angband/Hengband`                |

# X11 版の設定

## ウィンドウの数

既定では「メインウィンドウ + サブウィンドウ 2 つ」で起動する。
`--` の後ろに `-n<ウィンドウの数>` を付けると、ウィンドウの数を指定できる。
`-n1` ならメインウィンドウのみ、`-n8`（最大）なら「メインウィンドウ + サブウィンドウ 7 つ」になる。

```sh
./hengband -- -n1
```

> [!NOTE]
> `--` を付けずに `./hengband -n` とすると、「新しいキャラクターを作成する」という別のオプションとして扱われる。

## ウィンドウの位置・大きさ・フォント

環境変数を設定して起動すると、各ウィンドウの初期位置・大きさ・フォントを指定できる。

| 環境変数                   | 説明                                               |
| :--------------------- | :----------------------------------------------- |
| `ANGBAND_X11_AT_X_n`   | n 番目のウィンドウの X 座標                                 |
| `ANGBAND_X11_AT_Y_n`   | n 番目のウィンドウの Y 座標                                 |
| `ANGBAND_X11_COLS_n`   | n 番目のウィンドウの桁数                                    |
| `ANGBAND_X11_ROWS_n`   | n 番目のウィンドウの行数                                    |
| `ANGBAND_X11_IBOX_n`   | n 番目のウィンドウの左右の内側余白（ドット数、既定は 1）                   |
| `ANGBAND_X11_IBOY_n`   | n 番目のウィンドウの上下の内側余白（ドット数、既定は 1）                   |
| `ANGBAND_X11_WINDOW_n` | n 番目のウィンドウの大きさ・位置・内側余白をまとめて指定する（[後述](#まとめて指定する)） |
| `ANGBAND_X11_FONT_n`   | n 番目のウィンドウのフォント                                  |
| `ANGBAND_X11_FONT`     | `ANGBAND_X11_FONT_n` を指定していないウィンドウのフォント          |

`n` には 0〜7 を指定する。0 はメインウィンドウ、1〜7 はサブウィンドウを表す。
メインウィンドウは 80 桁 × 24 行より小さくできない。

以下は、メインウィンドウを横 120 桁・縦 40 行で画面左上（0, 0）に表示し、すべてのウィンドウで 24 ドットのビットマップフォントを使う例。
サブウィンドウの大きさと位置は指定していないので既定のままになる。

```sh
ANGBAND_X11_FONT="12x24,-*-*-medium-r-normal--24-*" ANGBAND_X11_AT_X_0=0 ANGBAND_X11_AT_Y_0=0 ANGBAND_X11_COLS_0=120 ANGBAND_X11_ROWS_0=40 ./hengband
```

> [!NOTE]
> [TrueType フォントに対応](#truetype-フォント対応) してビルドした場合は、既定で TrueType フォントを使うので、
> ここでのビットマップフォントの名前を使うには起動時に `-- -fb` を付ける（例: `./hengband -- -fb`）。

### まとめて指定する

`ANGBAND_X11_WINDOW_n` を使うと、大きさ・位置・内側余白を 1 つの環境変数にカンマ区切りでまとめて指定できる。

```text
ANGBAND_X11_WINDOW_n="桁数,行数[,X座標,Y座標[,左右の余白,上下の余白]]"
```

- 値は 2 個・4 個・6 個のいずれかで指定する。後ろの組は省略できるが、組の途中までの指定（3 個や 5 個）は無視される。
- `ANGBAND_X11_WINDOW_n` で指定した項目は、個別の環境変数（`ANGBAND_X11_COLS_n` など）より優先される。

上の例と同じ指定は、以下のように書ける。

```sh
ANGBAND_X11_FONT="12x24,-*-*-medium-r-normal--24-*" ANGBAND_X11_WINDOW_0="120,40,0,0" ./hengband
```

サブウィンドウも含めて配置を決めておく場合は、次のように書くと見通しがよい。

```sh
export ANGBAND_X11_WINDOW_0="120,40,0,0"     # メインウィンドウ
export ANGBAND_X11_WINDOW_1="60,20,1500,0"   # サブウィンドウ 1
export ANGBAND_X11_WINDOW_2="60,20,1500,520" # サブウィンドウ 2
./hengband
```

毎回指定するのが面倒なら、`~/.bashrc` などで `export` しておくとよい。

## TrueType フォント対応

Xft ライブラリ（`libxft-dev`）をインストールしてからビルドすると、TrueType フォントを使えるようになる。
`configure` が Xft を見つけると自動で有効にするので、オプションの指定は要らない。
ビットマップフォントと違って表示が滑らかで、フォントの大きさも自由に指定できる。

TrueType フォントに対応してビルドした場合、既定では TrueType フォントを使う。
起動時に `-- -fb` を付けるとビットマップフォント、`-- -ft` を付けると TrueType フォントを使う。

```sh
./hengband -- -fb    # ビットマップフォントで起動する
```

`configure` のオプションで、TrueType フォントへの対応を次のように変えられる。

| オプション      | 説明                                                                         |
| :-------------- | :--------------------------------------------------------------------------- |
| 指定なし        | Xft が見つかれば対応する。見つからなければ、その旨を表示して対応せずにビルドする |
| `--enable-xft`  | 必ず対応する。Xft が見つからなければ `configure` がエラーで止まる                |
| `--disable-xft` | Xft があっても対応しない（ビットマップフォントだけになる）                      |

> [!NOTE]
> 3.0.2.7-Beta 以前は、`--enable-xft` を付けたときだけ TrueType フォントに対応していた。
> Xft の自動検出は 3.0.2.7-Beta より後のバージョンで使える。現時点では develop ブランチのソースコードでのみ使える。
>
> また、3.0.2.2-Beta 以前は、`--enable-xft` を付けてビルドすると TrueType フォントしか使えなかった。
> 3.0.2.3-Beta 以降は、上記の `-- -fb` / `-- -ft` で起動時に切り替えられる。

### ビットマップフォントと TrueType フォントの違い

以下は 24 ドットのビットマップフォントを使った例。`xfonts-base` でインストールされる日本語フォントは明朝体の 24 ドットのみで（16 ドットのものはゴシック体）、大きさの微調整はできない。また、ジャギーが目立つ。

<img width="970" height="610" alt="image" src="https://github.com/user-attachments/assets/40343ae0-c114-495f-a698-309599ef1339" />

以下は TrueType フォント（Takao ゴシック）を使った例。ジャギーがなく滑らかに表示され、大きさも細かく指定できる。

<img width="967" height="600" alt="image" src="https://github.com/user-attachments/assets/0d744e67-c2d6-4221-b5a4-b7a5c50ffacd" />

明朝体が好みなら Takao 明朝も使える。

<img width="967" height="600" alt="image" src="https://github.com/user-attachments/assets/12bb5293-9771-407d-b71a-bb246ab9d1d0" />

### TrueType フォントを使う手順

一度 [手順](#手順) に従ってビルドした状態を想定する。

1. APT で Xft ライブラリと TrueType フォント（ここでは Takao フォント）をインストールする。

   ```sh
   sudo apt install libxft-dev fonts-takao
   ```

2. `configure` を実行し直し、再度ビルドする。Xft は `configure` のときに探すので、実行し直さないと有効にならない。

   ```sh
   ./configure
   make -j$(nproc)
   make install
   ```

   3.0.2.7-Beta 以前のソースコードでは、`./configure --enable-xft` とする。

3. 起動する。フォントを指定しなければ、既定の等幅フォント（fontconfig の `monospace`）が 24 ポイントで使われる。
   フォントを指定する場合は、環境変数 `ANGBAND_X11_FONT` に `フォント名-大きさ` の形式で指定する。
   以下は Takao ゴシックを 24 ポイントで指定し、メインウィンドウのみで起動する例。大きさは数値を変えれば自由に指定できる。

   ```sh
   ANGBAND_X11_FONT="TakaoGothic-24" ./hengband -- -n1
   ```

   使えるフォント名は `fc-list :lang=ja family` で確認できる。

# LTO を有効にしてビルドする

`configure` に `--enable-lto` を付けると、LTO（Link Time Optimization: リンク時の最適化）を有効にしてビルドする。
ソースファイルをまたいだ最適化が行われ、ゲームの動作が速くなる（計測では、通常のプレイで実行する命令数が 10〜25% 程度減った）。

```sh
./configure --enable-lto
make -j$(nproc)
make install
```

`--disable-japanese` などの他のオプションと組み合わせてもよい。

> [!NOTE]
> `--enable-lto` は 3.0.2.4-Beta より後のバージョンで使える。現時点では develop ブランチのソースコードでのみ使える。

一方で、ビルドにかかる時間は長くなる。特に、ソースファイルを 1 つ変えたときの再ビルドが大幅に遅くなる（計測では 3.2 秒から 16.6 秒になった）。
そのため、**遊ぶためにビルドするときは有効に、開発中は無効にしておく**のがおすすめである。

LTO を使うには、LTO 用のオブジェクトを扱える `ar` と `ranlib` が必要になる。`configure` は以下のものを自動で探して使う。

| コンパイラ | 使うツール                | 備考                                                                                    |
| :--------- | :------------------------ | :-------------------------------------------------------------------------------------- |
| GCC        | `gcc-ar` / `gcc-ranlib`   | GCC に含まれているので、追加のインストールは不要                                        |
| clang      | `llvm-ar` / `llvm-ranlib` | 見つからないと `configure` がエラーで止まる。`sudo apt install llvm` でインストールする |

それでも `configure` が「LTO を使えない」というエラーで止まる場合は、`AR` と `RANLIB` で使うツールを指定する。

```sh
./configure --enable-lto AR=gcc-ar RANLIB=gcc-ranlib
```

# 最新版へのアップデート

クローンしたディレクトリで以下を実行すると、ソースコードを最新版に更新できる。

```sh
cd $HOME/hengband
git pull --recurse-submodules
```

`--recurse-submodules` を付けると、サブモジュール（`lib/xtra`）も一緒に更新される。
その後、[STEP 3. ビルド](#step-3-ビルド) の手順で再度ビルドすれば最新版になる。
