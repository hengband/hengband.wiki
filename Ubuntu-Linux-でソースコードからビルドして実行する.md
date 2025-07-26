# 概要

Ubuntu Linuxにおいて変愚蛮怒をソースコードからビルドして実行する方法を記載する。
ここで記載している手順はUbuntu 24.04 LTSを想定しているが、他のDebian系列のディストリビューションでも基本的に同様の手順で可能なはずである。

それ以外のLinuxディストリビューションやmacOSを含むUNIX系OSの場合でも、[ビルドに必要なパッケージのインストール](#STEP1.ビルドに必要なパッケージのインストール)で示したものと同等のパッケージをインストールすればビルド可能と思われる。

# 手順

## STEP 1. ビルドに必要なパッケージのインストール

APTコマンドを使用してビルドに必要なパッケージをインストールする。

```sh
sudo apt install build-essential git automake autoconf pkg-config nkf xfonts-base libx11-dev libncurses-dev libcurl4-openssl-dev
```

## STEP 2. リポジトリのクローン（ソースコードのダウンロード）

Gitコマンドで変愚蛮怒の公式リポジトリからリポジトリをクローンする。
以下はホームディレクトリ直下にhengbandディレクトリを作り、そこにクローンする例。

```sh
git clone --recursive https://github.com/hengband/hengband.git $HOME/hengband
```

### 最新版へのアップデート

最新版がリリースされた場合、以前にリポジトリをクローンしたディレクトリで以下のコマンドを実行すると最新版のソースコードに更新できる。

```sh
cd $HOME/hengband    # リポジトリをクローンしたディレクトリへ移動
git pull
```

## STEP 3. ビルドする

ここではユーザディレクトリで変愚蛮怒を実行するためにビルドする方法を示す。
`/usr/local/games`などのシステムディレクトリにインストールして実行する場合は`configure`にオプションを与えたり、適切なユーザ・権限を設定する必要があり煩雑なので割愛する。

1. bootstrapを実行する

   ```sh
   ./bootstrap
   ```

   実行すると、configure が生成される。

2. configureを実行する

   ```sh
   ./configure
   ```

3. makeを実行する

   ```sh
   make -j $(nproc)
   ```

   `-j $(nproc)` はCPUのコア数の数だけ並列コンパイルすることを指定する（ビルド速度の向上）。
   完了すると、`src`ディレクトリに実行ファイル`hengband`が生成される。

4. make install を実行する

   ```sh
   make install
   ```

   `src`ディレクトリの`hengband`がトップディレクトリにコピーされる。

## STEP 4. ゲームを起動する

ここではX11版を起動することを想定する。GCU(ncurses)版については割愛する。
リポジトリをクローンしたトップディレクトリで`hengband`を実行するとゲームが起動する。

```
./hengband
```

デフォルトでは メインウィンドウ+サブウィンドウ2つ で起動する。
次のようにオプションを与えると、ウィンドウの数を指定できる。（`-n1`であればメインウィンドウのみ、`-n8`(最大)で「メインウィンドウ+サブウィンドウ7つ」）

```
./hengband -- -n<ウィンドウの数>
```

その他のオプションについては、`./hengband --help` を実行すると確認できる。

### ウィンドウの位置・大きさ・フォントの設定

各種環境変数を設定して起動すると、起動時のウィンドウの初期位置・大きさと、ウィンドウで使用するフォントを指定できる。

|環境変数|説明|
|:----|:---|
|ANGBAND_X11_AT_X_n|n番目のウィンドウのX座標|
|ANGBAND_X11_AT_Y_n|n番目のウィンドウのY座標|
|ANGBAND_X11_COLS_n|n番目のウィンドウの桁数|
|ANGBAND_X11_ROWS_n|n番目のウィンドウの行数|
|ANGBNAD_X11_FONT_n|n番目のウィンドウのフォント|
|ANGBNAD_X11_FONT|ANGBAND_X11_FONT_nが指定されていないウィンドウのフォント|

`n`は0～7を指定し、0はメインウィンドウ、1-7はそれぞれのサブウィンドウを示す。

以下はメインウィンドウを横120桁・縦40行で画面左上(10,10)の位置に表示、サブウィンドウはデフォルトの大きさで位置未指定、すべてのウィンドウ共通で24ドットフォントを指定して起動する例。

```
ANGBAND_X11_FONT="12x24,-*-*-medium-r-normal--24-*" ANGBAND_X11_AT_X_0="0" ANGBAND_X11_AT_Y_0="0" ANGBAND_X11_COLS_0="120" ANGBAND_X11_ROWS_0="40" ./hengband 
```

# その他

## TrueTypeフォント対応

Xftサポートを有効にしてビルドすることで、TrueTypeフォントを使用することができる。ビットマップフォントと違い表示が滑らかで、フォントサイズも固定ではなく自由に指定することができる。なお、Xftサポートを有効にするとTrueTypeフォントのみ使用でき、ビットマップフォントを使用することはできない。

### ビットマップフォントとTrueTypeフォントの差

以下は24ドットビットマップフォントを使用した例。xfonts-base でインストールされるものは明朝体しかなく、フォントサイズも24ドットしかなく（16ドットのビットマップフォントもインストールされるがこちらはゴシック体）微調整はできない。また、ジャギーが目立つ。

<img width="970" height="610" alt="image" src="https://github.com/user-attachments/assets/40343ae0-c114-495f-a698-309599ef1339" />

以下はTrueTypeフォント(Takaoゴシック)を使用した例。ジャギーがなく滑らかに表示される。また、フォントサイズを細かく指定できる。

<img width="967" height="600" alt="image" src="https://github.com/user-attachments/assets/0d744e67-c2d6-4221-b5a4-b7a5c50ffacd" />

明朝体が好みならTakao明朝も使用できる。

<img width="967" height="600" alt="image" src="https://github.com/user-attachments/assets/12bb5293-9771-407d-b71a-bb246ab9d1d0" />


### TrueTypeフォントに対応する手順

1度 [手順](#手順) に従ってビルドをした状態であることを想定する。

1. APTコマンドを使用してXftライブラリとTrueTypeフォント（ここではTakaoフォントを使用）をインストールする。

   ```sh
   sudo apt install libxft-dev fonts-takao
   ```

2. [Step 3. ビルドする](#Step3.ビルドする) に従って再度ビルドを行う。但し、この途中の configure を実行する手順で以下のようにXftサポートを有効にするオプションを指定する。

   ```sh
   ./configure --enable-xft
   ```

3. ビルドが完了したら、環境変数 `ANGBAND_X11_FONT` にTrueTypeフォントを指定して起動する。以下はTakaoフォントの「Takaoゴシック」を24ポイントの大きさで指定してメインウィンドウのみで起動する例。ビットマップフォントとは違い、フォントの大きさは数値を変えれば自由に指定できる。

   ```
   ANGBAND_X11_FONT="TakaoGothic-24" ./hengband -- -n1
   ```

## 最新版へのアップデート

最新版がリリースされた場合、以前にリポジトリをクローンしたディレクトリで以下のコマンドを実行すると最新版のソースコードに更新できる。

```sh
cd $HOME/hengband    # リポジトリをクローンしたディレクトリへ移動
git pull
```

この後、再度[Step 3. ビルドする](#Step3.ビルドする)を行うことで、最新版をビルドすることができる。