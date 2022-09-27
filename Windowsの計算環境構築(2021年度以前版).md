名古屋大学プラズマ理論研究室(P研)の大学院生用に計算環境構築について説明をまとめたものを、情報科学概論Iの受講者向けに再編しました。

***注意***  
- ***以下の通り行えば必ず環境構築できることを保証するものではありません。自己責任でお願いします。***
- 基本的には[[Windowsの計算環境構築(2022年度版)|Windowsの計算環境構築(2022年度版)]]の方法を先に試すことを推奨します。WSL2によるGUIアプリの利用にPCが対応してない場合に、MobaXtermを利用する方法を以下で紹介しています。

## 概要
目標: MobaXtermをターミナル兼Xサーバとして利用する。WSLを利用してWindowsローカルPC上にUnix/Linux利用環境を構築し、そのWSLにMobaXtermからログインするようなイメージ。PythonはMinicondaを利用して自分のホームディレクトリ下に構築し、自由にパッケージの追加や削除を行えるようにする。

- Windows上でインストールするソフトウェア
    - MobaXterm（Windows上で動作する X server / SSH cliant / ターミナル）
    - Windows Subsystem for Linux (略称：WSL。Windows10上でLinuxのバイナリ実行ファイルをネイティブ実行できるようになる。)
- ターミナルからWSLにインストールするソフトウェア
    - build-essential # Cコンパイラ等
    - gnuplot # グラフ描画ソフト（講義で説明する予定はないが、便利のため）
    - wget # Webコンテンツダウンローダ
    - Miniconda3 # Python環境
    - （必要に応じて）texlive # LaTeX環境

## 目次
 1. WSLのインストール
 2. Cコンパイラなどの環境構築（apt コマンド）
 3. Python環境構築１（Miniconda3のインストール）
 4. Python環境構築２（conda コマンドによる仮想環境作成、追加パッケージのインストール）
 5. Python環境構築３（Jupyter Labの動作確認）
 6. （必要に応じて）LaTeX環境構築

Windows上での開発環境の構築についてです。2021年度向けに少し整理しなおしました。

目標としては、MobaXtermをターミナルとし、P研クラスタや外部スパコンなどではSSHログインして利用、ローカルPC上ではWSLを利用することで、外部でもローカルでも変わらないUnix/Linux環境を構築する。

- Windows上でインストールするソフトウェア
    - MobaXterm（Windows上で動作する X server / SSH cliant / ターミナル）
    - Windows Subsystem for Linux (略称：WSL。Windows10上でLinuxのバイナリ実行ファイルをネイティブ実行できるようになる。)
- ターミナルからWSLにインストールするソフトウェア（必須）
    - gfortran # Fortran コンパイラ
    - gnuplot # グラフ描画ソフト。PythonでMatplotlibを使ってもよい。
    - make # Makefileによるプログラムのコンパイル
    - imagemagick # 画像変換・動画作成ツール
    - wget # Webコンテンツダウンローダ
    - Miniconda3 # Python環境
- 必要に応じて追加するソフトウェア
    - ParaView # 3次元可視化ソフトウェア
    - TexLive # TeX文書, PDF作成
    - Spack # 高性能計算向けソフトウェアパッケージ管理システム


## 目次
 1. WSLのインストール
 2. MobaXtermのインストール
 3. Fortranなどの環境構築（apt コマンド）
 4. Python環境構築１（Miniconda3のインストール）
 5. Python環境構築２（conda コマンドによる仮想環境作成、追加パッケージのインストール）
 6. Python環境構築３（Jupyter Labの動作確認）
 7. （必要に応じて）ParaView環境構築
 8. （必要に応じて）LaTeX環境構築
 9. （必要に応じて）Spack環境構築


## １．WSLのインストール
（※以下では、比較的簡単なWSLの設定方法を説明します。機能をフルに引き出そうと思うとWSL2を利用する方が良いのですが、設定がややこしい、最新のOSのみ対応など、条件が多いので割愛します。WSL2を使ってみたい人は自己責任でリンク先を参照。[Windows 10 用 Windows Subsystem for Linux のインストール ガイド](https://docs.microsoft.com/ja-jp/windows/wsl/install-win10#manual-installation-steps)）

[コントロールパネル] - [プログラム] - [プログラムと機能] - [Windowsの機能の有効化または無効化] ダイアログを開き、[Linux用Windowsサブシステム] にチェックを入れてOK。PCを再起動する。
![wsl01a](https://user-images.githubusercontent.com/61172338/114126682-e340f900-9933-11eb-88d0-a34d72e7f33f.png)  
Microsoft Storeを起動し、検索ボックスに「WSL」と入力して、検索結果から「Ubuntu」を選択する。
![wsl02](https://user-images.githubusercontent.com/61172338/78208529-91bf8c00-74df-11ea-9076-0a2710e34d63.jpg)  
[入手]から[インストール]し、[起動]する。初期設定としてユーザー名とパスワードを設定する。
![wsl03](https://user-images.githubusercontent.com/61172338/78208538-94ba7c80-74df-11ea-9b82-af091d7d86f5.jpg)  
これでWSLの準備は完了。exitで終了する。


## ２．MobaXtermのインストール
https://mobaxterm.mobatek.net/  ホームページから、[Download] - [Home eddition (free)] - [MobaXterm Home Edition (Portable edition)]をダウンロード。Zipファイルを展開し、MobaXterm_Personal_(バージョン番号).exeを起動。
![moba01](https://user-images.githubusercontent.com/61172338/78208559-a1d76b80-74df-11ea-80df-de9c77fd4891.jpg)  
この時点で、[User sessions]内の[WSL Ubuntu]をクリックすると、WSLによるLinux環境が利用できる。

★重要★
WSL固有のコマンドとして、[explorer.exe] がある。これは、WSL上のディレクトリをWindowsのエクスプローラーで表示するもので、WSL上で開発したコードや出力データを手元に持ってくるときに重宝する。使い方は、
~~~
$ explorer.exe （ディレクトリ名）
~~~
![moba02](https://user-images.githubusercontent.com/61172338/78208573-ac920080-74df-11ea-8732-68694284d057.jpg)  
また、Windowsから見ると、WSLのホームディレクトリは \\\\wsl$\Ubuntu\home\（ユーザー名）となる。
逆に、WSLから見ると、Windowsファイルシステムは /mnt/ 以下に見える。例えば、Cドライブは /mnt/c/ 。



## ３．Fortranなどの環境構築（apt コマンド）
MobaXterm の WSL Ubuntu を起動し、ターミナル上でパッケージのアップデート・インストールを行う。root権限で実行する必要があるので "sudo" を apt コマンドの前につける。apt コマンドは、Debian系Linuxのパッケージ管理用コマンドで、パッケージ間の依存性解決・ダウンロード・インストールを自動で行ってくれる。
※apt がうまく動作しない場合、セキュリティソフトの設定の問題の場合がある。セキュリティソフトを最新にアップデートする、MobaXtermを例外に加えるなどの対処を試してみる。
~~~
$ sudo apt update    # 更新プログラムの確認（途中、WSLのパスワードを聞かれる）
$ sudo apt upgrade   # 更新プログラムのインストール（途中、Do you want to continue?には y と答える）
~~~
![apt01](https://user-images.githubusercontent.com/61172338/78208616-c6334800-74df-11ea-9a3a-1cd13ee774fe.jpg)  
さらに、途中 Restart services during package upgrades without asking? と聞かれる。どちらでもよいが、ひとまず yes で進む。
![apt02](https://user-images.githubusercontent.com/61172338/78208626-cb909280-74df-11ea-99fa-1ca38ab61d30.jpg)  
これで、既存パッケージ群のアップデート完了。次に、gfortran, gnuplot, make, imagemagick, wget をインストールする。
~~~
$ sudo apt install gfortran gnuplot make imagemagick wget
~~~
適切にインストールされていれば、$ which gfortran などとコマンドの場所を確認すると、 /usr/bin/gfortran と返答が返ってくる。また、gnuplotを起動して plot x など入力し、ちゃんと描画できるか確認しておく。
![apt03](https://user-images.githubusercontent.com/61172338/78208651-d64b2780-74df-11ea-9cf8-e5f2d1544e22.jpg)



## ４．Python環境構築１（Miniconda3のインストール）
https://docs.conda.io/en/latest/  ホームページからもダウンロードできるが、WSL上では wget コマンドでダウンロードしてくる方が手っ取り早い。また、ローカルPCのみならず、P研クラスタや外部スパコンでも環境構築が応用できるように、ホームディレクトリ以下にインストールする。Python環境構築の参考資料：
[スパコンで機械学習（Python環境構築編）東京大学情報基盤センター.pdf](https://github.com/P-Lab-NU/Docs/files/4418782/Python.pdf)

~~~
$ cd           # ホームディレクトリに移動
$ mkdir mylib  # ホームディレクトリ下に mylib/ という各種ソフトウェアインストール用の場所を確保。
$ cd mylib/    # ~/mylib/ に移動。
$ wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh    # Linux用Miniconda3インストーラをダウンロード。
$ chmod +x Miniconda3-latest-Linux-x86_64.sh    # インストーラに実行権限を付与。
$ ./Miniconda3-latest-Linux-x86_64.sh -p ~/mylib/Miniconda3    # ~/mylib/Miniconda3内にインストールを実行。 
~~~
途中、「ライセンスの承諾?」→yes,「Miniconda3の初期化?」→yes。インストール後、再起動するように指示あり。
![conda01](https://user-images.githubusercontent.com/61172338/78208754-24602b00-74e0-11ea-8686-1dce140b4843.jpg)  
ターミナルを再起動すると、bashのプロンプトの前に (base) という表示が追加されていればインストールできている。
![conda02](https://user-images.githubusercontent.com/61172338/78208760-2924df00-74e0-11ea-8090-7bcafb65028f.jpg)  
さらに、Miniconda3のアップデートを行っておく。
~~~
$ conda update conda
$ conda remove conda-build
$ conda update --all
~~~



## ５．Python環境構築２（conda コマンドによる仮想環境作成、追加パッケージのインストール）
Miniconda3はAnaconda3の最小パッケージ群なので、必要なパッケージを conda コマンドにより追加する。ただし、Pythonの環境設定は依存関係が複雑でこじれると厄介らしいので、いつでもきれいにできるように仮想環境を作成してその中で開発環境を構築する。

conda コマンドの使い方は付属のヘルプ conda -h や conda create -h などをみれば詳しい。仮想環境周りの典型的なコマンドをいくつか載せておく。

| コマンド | 説明 |
| --- | --- |
| $ conda info -e | 全仮想環境名を表示。|
| $ conda create -n (仮想環境名) (パッケージ名)  | 指定パッケージをインストールした新規仮想環境を作成。|
| $ conda remove -n (仮想環境名) --all | 仮想環境を丸ごと削除。|
| $ conda activate (仮想環境名)  | 指定仮想環境を有効化。|
| $ conda deactivate | 仮想環境を無効化。(base) に戻る。|

以下では仮想環境 (pken) を作成して、そこに jupyterlab, numpy, scipy, matplotlib を追加する。
~~~
$ conda create -n pken jupyterlab numpy scipy matplotlib    # 仮想環境 (pken) 作成
$ conda activate pken    # (pken) を有効化。
~~~
![conda03](https://user-images.githubusercontent.com/61172338/78208915-8b7ddf80-74e0-11ea-8ce1-6fdbdd3b0d72.jpg)  

仮想環境 (pken) を有効化すると、プロンプトの前の表示が (base) から (pken) に変わる。さらに、numpyを使った計算やmatplotlibで描画できるか試してみよう。
~~~
$ python
>>> import matplotlib.pyplot as plt
>>> import numpy as np
>>> x=np.linspace(0,10,100)
>>> y=np.sin(x)
>>> plt.scatter(x,y)
>>> plt.show()
~~~
![conda04](https://user-images.githubusercontent.com/61172338/78209479-17443b80-74e2-11ea-9c5b-fa1bf6291d33.jpg)  
さらに、パッケージを追加する場合は、大概は
~~~
$ conda intall (パッケージ名)
~~~
でよいが、デフォルトの配布先以外（conda-forge など）からでないとインストールできないパッケージもたまにある。`$ conda install -c conda-forge (パッケージ名)`
また、Anaconda Cloud  https://anaconda.org/  でパッケージ名を検索すれば、インストール方法が出てくる。P研の研究周辺で必要に応じてインストールするパッケージは以下の通り。
~~~
$ conda install dask netcdf4 xarray      # NetCDFファイルの読み込みに。
$ conda install -c conda-forge f90nml    # Fortran90のnamelistファイルの読み込みに。
$ conda install -c conda-forge pyevtk    # VTKファイルの書き出しに。
$ conda install networkx pygraphviz      # ネットワーク可視化に。
$ conda install scikit-learn tensorflow keras    # ニューラルネットワークモデルの構築に。
~~~

ちなみに、ターミナルを起動する度に手動で仮想環境 (pken) を有効化するのが面倒な人は、シェル環境設定ファイル ~/.bashrc の末尾に "conda activate pken" と書き足しておくとよい。



## ６．Python環境構築３（Jupyter Labの動作確認）
Jupyter Lab はWebブラウザ上で動作するPythonの対話型実行環境です。

【便利な点】
- 解析プログラムを作る際に、コードの一部分だけ実行することが可能。
- ノートブックの形で、途中解析結果を確認したり、Markdownでメモを残したりできるので、コード開発に便利。

【不便な点】
- 試行錯誤の経過を覚えているので、消したつもりの変数が残ったまま作業していたりする。後になって、コードを動かし直したら、変数が定義されてなかったり。
→【対応策】たまにコード全体を再実行して検証。再起動またはメニューバーの [Kernel] - [Restart Kernel] を利用。
- ある程度解析コードが定型化してきたら、大量処理をするのはノートブック( .ipynbファイル)ではなく、スクリプト( .pyファイル)の方が便利。
→【対応策】一時的な対話的処理や解析コード開発段階はJupyter Labのノートブックを利用し、必要に応じてスクリプト化。コマンドライン上で、`$ jupyter nbconvert --to python (ノートブック名).ipynb`

起動方法：
通常、`$ jupyter lab` と打ち込むとWebブラウザが起動し、Jupyter Lab の環境が表示されるのですが、今回のMobaXterm+WSL環境中では、jupyterlabはWSL(Unix環境)上にインストールされているのに、WebブラウザはWindows上にあるために、そのままではうまくいきません。
~~~
$ jupyter lab --no-browser
~~~
![jl01](https://user-images.githubusercontent.com/61172338/78209496-24f9c100-74e2-11ea-8ea4-34860f3262af.png)  
でWSL上のJupyter Labを起動し、別途開いておいたWebブラウザで、表示されるアドレスにアクセスすることで、Jupyter Lab の環境が表示されます。若干面倒ですが、外部スパコン上で Jupyter Lab を使う場合も似たような状況（むしろさらにIPアドレスやポートの設定が加わる）なので割り切りましょう。  
![jl02](https://user-images.githubusercontent.com/61172338/78209512-2d51fc00-74e2-11ea-8a5b-8e507cc1966c.png)  
※ちなみに、前山のテストした範囲では、以下の2ステップの設定で`$ jl` のコマンド入力のみで Jupyter Lab 環境が表示できるようになりました。興味があればお試しください。
(i) Jupyter Lab起動時のトークンを指定。Jupyter環境設定ファイル ~/.jupyter/jupyter_notebook_config.py を開いて362行目辺り、
~~~
c.NotebookApp.token = '8f53...4a9bのような任意のトークン'
~~~
(ii) 以下のエイリアスをシェル環境設定ファイル ~/.bashrc の末尾に追加。
~~~
alias jl='/mnt/c/Program\ Files/Mozilla\ Firefox/firefox.exe -url="localhost:8888/?token=8f53...4a9b" ; jupyter lab --notebook-dir=~/ --no-browser'
~~~
意味は、jlというコマンドを定義。「CドライブにあるWebブラウザ firefox.exe をアドレス指定"localhost:8888/?token=8f53...4a9b"で起動。それが終わったら、 jupyter lab をホームディレクトリ ~/ の下でブラウザ立ち上げ無しで起動。」



## ７．（必要に応じて）ParaView環境構築
https://www.paraview.org/  からWSLにダウンロード・インストールで出来ると思いますが、WSL上でのParaView利用はまだ試していません。やってみた人、情報求む。
※少なくとも、WindowsからWSL内のファイルにアクセスしたり、逆にWSLからWindows上のファイルにアクセスしたりすると遅くなるので、Windows用Paraviewをインストールして使う場合は、ファイルもWindows側に置いてからアクセスするようにする。



## ８．（必要に応じて）LaTeX環境構築
WSL上でもLaTeXを使いたい場合（GKVコードのfig_stdoutとか）。常にWindows側でしかTeX文書を編集しない場合はインストール不要。
~~~
sudo apt install texlive-lang-cjk   # 中日韓語版TeX Live → platex, dvipdfm コマンドが使えるようになる。
sudo apt install texlive-fonts-recommended texlive-fonts-extra    # TeX 用拡張フォント
sudo apt install evince    # PDFビューア（もしWSL上になければ）
~~~



## ９．（必要に応じて）Spack環境構築
SpackはLawrence Livermore National Laboratoryで開発されているスパコン向けのパッケージ管理ツールで、各自のローカル環境下に様々な数値計算用パッケージをインストールして使用することができます。基本的にすべてソースからbuildするようなので、ちょっと時間はかかります。並列計算周りは Spack に一本化すると、以下のローカルのspackディレクトリを削除するだけで完全消去可能なので、環境が汚れなくてよさそう。
[https://spack.readthedocs.io/en/latest/](https://spack.readthedocs.io/en/latest/)  
※少し試してみた限り、環境によってコンパイルが中断されてしまったり、まだ使い方には癖がありそうなので、そのうち別のIssueにまとめたいと思います。




### 蛇足
※MobaXterm+WSL環境構築の動機
MobaXtermだけでもLinux環境をエミュレートできるが、その実態はCygwin同様Windows向けにコンパイルされたバイナリベースで構築されているので、Linuxのバイナリ実行ファイルを他からダウンロードしてきてネイティブ実行することはできない。例えば、Python環境としてMinicondaを利用するには、Windows版Minicondaをインストールする必要があり、しかもMobaXtermからWindows版Minicondaへのパスを通すだけではだめでいろいろ設定がいる模様。前山はスタックしてしまいました。というか、ローカルWindowsのためだけに特化した環境構築のあれこれで悩みたくない。
→ MobaXterm+WSLは、外部でもローカルでも変わらないUnix/Linux環境を構築できるのがメリット。Windowsの中にWSLがあるというよりは、ネットワーク経由でWSLというLinux環境にログインしている感覚。

※MobaXtermは単なるX Serverが使えるターミナルとしてしか利用しないので、Portable editionで十分だが、Installer editionでももちろん問題ない。
