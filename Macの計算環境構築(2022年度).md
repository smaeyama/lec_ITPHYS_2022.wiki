# Macの計算環境構築(2022年度)

名古屋大学プラズマ理論研究室(P研)の大学院生用に計算環境構築について説明をまとめたものを、情報科学概論Iの受講者向けに再編しました。

***注意***  
- ***情報科学概論では、理学サテライトラボ（A250講義室）の利用を推奨***しています。あくまで自分のPC上でも環境構築してみたいという人向けの参考資料です。
- ***以下の通り行えば必ず環境構築できることを保証するものではありません。自己責任でお願いします。***


## 概要
目標: Mac上でのプログラミング環境を構築する。PythonはMinicondaを利用して自分のホームディレクトリ下に構築し、自由にパッケージの追加や削除を行えるようにする。

- Mac上でインストールするソフトウェア
    - Xcode
- ターミナルからWSLにインストールするソフトウェア
    - brew # パッケージ管理ソフト Homebrew
    - gcc # Cコンパイラ等
    - gnuplot # グラフ描画ソフト（講義で説明する予定はないが、便利のため）
    - wget # Webコンテンツダウンローダ
    - Miniconda3 # Python環境
    - （必要に応じて）texlive # LaTeX環境


## 目次
　　１．統合開発環境 Xcode をインストール  
　　２．パッケージ管理ツール Homebrew をインストール  
　　３．計算環境 gcc, gnuplot, wget のインストール  
　　４．Python環境構築１（Miniconda3 のインストール）  
　　５．Python環境構築２（conda コマンドによる仮想環境作成、追加パッケージのインストール）  
　　６．Python環境構築３（Jupyter Lab のインストール）  
　　７．（必要に応じて）LaTeX のインストール  



## １．統合開発環境 Xcode をインストール
App Store を起動し、Xcode と検索。[入手] - [インストール]と進む。（インストールにはApple IDが必要）  
![xcode01](https://user-images.githubusercontent.com/61172338/78206207-2bd00600-74d9-11ea-8030-cc9f7f940c82.png)  
Xcodeを立ち上げると、初期同意画面が開くので [Agree]する。コンポーネントのインストールが終わったら閉じる。  
![xcode02](https://user-images.githubusercontent.com/61172338/78206214-32f71400-74d9-11ea-8ff6-c709612e3742.png)  
ターミナルを立ち上げて(Launchpad で terminal と検索)、以下のコマンドを入力し、Xcode Command Line Tools もインストール。  
```
xcode-select  --install
```
![xcode03](https://user-images.githubusercontent.com/61172338/78206220-34284100-74d9-11ea-89db-cf1a12137021.png)



## ２．パッケージ管理ツール Homebrew をインストール
ターミナルに以下のコマンドを入力。
***コマンドが更新されている可能性があるので、必ず[Homebrewホームページ](https://brew.sh/index_ja)で最新のコマンドを確認して実施すること。***
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```
途中、インストールを進めるか聞かれた場合は Enter。完了後、インストールできたか以下のコマンドで確認。
```
brew -v
```
![brew01](https://user-images.githubusercontent.com/61172338/78206336-80738100-74d9-11ea-9a3a-dd363cae7727.png)  


## ３．計算環境 gcc, gnuplot, wget のインストール
Homebrew を利用して各種ソフトウェアのインストールを行う。以下のコマンドを入力。
```
brew install gcc gnuplot wget
```
インストールできたか、`which gnuplot`などとして確認する。また、gnuplotを起動して plot x など入力し、ちゃんと描画できるか確認しておく。  
![gnuplot01](https://user-images.githubusercontent.com/61172338/78206348-8d907000-74d9-11ea-9d82-4a3130917418.png)  



## ４．Python環境構築１（Miniconda3のインストール）
https://docs.conda.io/en/latest/  ホームページからもダウンロードできるが、ターミナル上では wget コマンドでダウンロードしてくる方が手っ取り早い。また、ローカルPCのみならず、外部スパコンなどでも環境構築が応用できるように、ホームディレクトリ以下にインストールする。
```
cd    # ホームディレクトリに移動
mkdir mylib    # ホームディレクトリ下に mylib/ という各種ソフトウェアインストール用の場所を確保
cd mylib/    # ~/mylib/ に移動。
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh    # MacOSX用Miniconda3インストーラ(bash)をダウンロード。
chmod +x Miniconda3-latest-MacOSX-x86_64.sh    # インストーラに実行権限を付与。
./Miniconda3-latest-MacOSX-x86_64.sh -p ~/mylib/Miniconda3    # ~/mylib/Miniconda3内にインストールを実行。 
```
途中、「ライセンスの承諾?」→yes,「Miniconda3の初期化?」→yes。インストール後、再起動するように指示あり。  
![conda01](https://user-images.githubusercontent.com/61172338/78206851-eca2b480-74da-11ea-9d6b-715e7e532690.png)  
ターミナルを再起動すると、プロンプトの前に (base) という表示が追加されていればインストールできている。  
![conda02](https://user-images.githubusercontent.com/61172338/78206862-f2989580-74da-11ea-8f55-939ca8ab83e1.png)  
さらに、Miniconda3のアップデートを行っておく。  
```
conda update conda
conda update --all
```



## ５．Python環境構築２（conda コマンドによる仮想環境作成、追加パッケージのインストール）
Miniconda3はAnaconda3の最小パッケージ群なので、必要なパッケージを conda コマンドにより追加する。ただし、Pythonの環境設定は依存関係が複雑でこじれると厄介らしいので、いつでもきれいにできるように仮想環境を作成してその中で開発環境を構築する。

conda コマンドの使い方は付属のヘルプ conda -h や conda create -h などをみれば詳しい。仮想環境周りの典型的なコマンドをいくつか載せておく。

| コマンド | 説明 |
| --- | --- |
| conda info -e | 全仮想環境名を表示。|
| conda create -n (仮想環境名) (パッケージ名) | 指定パッケージをインストールした新規仮想環境を作成。|
| conda remove -n (仮想環境名) --all | 仮想環境を丸ごと削除。|
| conda activate (仮想環境名) | 指定仮想環境を有効化。|
| conda deactivate | 仮想環境を無効化。(base) に戻る。|

以下では仮想環境 (pken) を作成して、そこに jupyterlab, numpy, scipy, matplotlib を追加する。
```
conda create -n pken jupyterlab numpy scipy matplotlib    # 仮想環境 (pken) 作成
conda activate pken    # (pken) を有効化。
```
![conda03](https://user-images.githubusercontent.com/61172338/78207400-83bc3c00-74dc-11ea-8b80-c0e3d592753b.png)  
仮想環境 (pken) を有効化すると、プロンプトの前の表示が (base) から (pken) に変わる。さらに、numpyを使った計算やmatplotlibで描画できるか試してみよう。`python`を起動し、以下の簡単なスクリプトを入力してみる。
```
import matplotlib.pyplot as plt
import numpy as np
x=np.linspace(0,10,100)
y=np.sin(x)
plt.scatter(x,y)
plt.show()
```
![conda04](https://user-images.githubusercontent.com/61172338/78207413-8b7be080-74dc-11ea-940a-97b7b3ff77ca.png)  

#### 自動 activate
シェル環境設定ファイル \~/.bashrc の末尾に `conda activate pken` と書き足し保存しておくと、ターミナルを起動する際に自動的に仮想環境(pken)を有効化してくれる。  
![bashrc](https://user-images.githubusercontent.com/61172338/154182326-d1800b22-bfeb-4e4e-8084-93775f2aa196.png)  
※\~/.bashrcの書き換えに不安がある人は、ターミナルを起動する度に`conda activate pken`と毎回打ち込んで、手動で仮想環境 (pken) を有効化してもよい。

#### 追加パッケージのインストール
さらに、パッケージを追加する場合は、大概は
```
conda install (パッケージ名)
```
でよいが、デフォルトの配布先以外（conda-forge など）からでないとインストールできないパッケージもたまにある。`conda install -c conda-forge (パッケージ名)` 
また、Anaconda Cloud  https://anaconda.org/  でパッケージ名を検索すれば、インストール方法が出てくる。


## ６．Python環境構築３（Jupyter Lab のインストール）
Jupyter Lab はWebブラウザ上で動作するPythonの対話型実行環境です。

【便利な点】
- 解析プログラムを作る際に、コードの一部分だけ実行することが可能。
- ノートブックの形で、途中解析結果を確認したり、Markdownでメモを残したりできるので、コード開発に便利。  

【不便な点】
- 試行錯誤の経過を覚えているので、消したつもりの変数が残ったまま作業していたりする。後になって、コードを動かし直したら、変数が定義されてなかったり。
→【対応策】たまにコード全体を再実行して検証。再起動またはメニューバーの [Kernel] - [Restart Kernel] を利用。
- ある程度解析コードが定型化してきたら、大量処理をするのはノートブック( .ipynbファイル)ではなく、スクリプト( .pyファイル)の方が便利。
→【対応策】一時的な対話的処理や解析コード開発段階はJupyter Labのノートブックを利用し、必要に応じてスクリプト化。コマンドライン上で、`jupyter nbconvert --to python (ノートブック名).ipynb`

#### Jupyter Lab の起動
```
jupyter lab
```
![jupyter01](https://user-images.githubusercontent.com/61172338/78207479-c54ce700-74dc-11ea-9ef5-e389b062c7d3.png)


## ７．（必要に応じて）LaTex のインストール
ターミナル操作でLaTeXを使いたい場合はインストールする。OverleafなどのクラウドLaTeXしか利用しない場合は不要。

Homebrewを利用してTeX Live (MacTeX) を以下のコマンドでインストールする。1行目に時間がかかるので、余裕があるときに行う。
```
brew cask install mactex
sudo tlmgr update --self --all
sudo tlmgr paper a4
```