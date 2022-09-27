名古屋大学プラズマ理論研究室(P研)の大学院生用に計算環境構築について説明をまとめたものを、情報科学概論Iの受講者向けに再編しました。\\
***注意***\\
- 以下の通り行えば必ず環境構築できることを保証するものではありません。自己責任でお願いします。
- 特に、WSL2によるGUIアプリの利用は比較的新しい(2021年以降の)機能なので、PCによっては対応していない可能性があります。以下の方法でうまくいかない場合でも、P研の2021年度以前の方法で環境構築できる可能性があります。


Windows上での開発環境の構築についてです。2022年度向けに整理しなおしました。WSLの開発が進んだおかげで、インストールが劇的に簡単になり、MobaXtermも不要になりました。

目標としては、WindowsローカルPC上ではWSLを利用することで、Unix/Linux環境を構築する。P研クラスタや外部スパコンなどではWSLからSSHログインやSCPファイル転送を利用することになります。

- Windows上でインストールするソフトウェア
    - Windows Subsystem for Linux (略称：WSL。Windows上でLinuxのバイナリ実行ファイルをネイティブ実行できるようになる。GUI表示に必要なX serverなども自動で連動してくれるようになった。)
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
 2. Fortranなどの環境構築（apt コマンド）
 3. Python環境構築１（Miniconda3のインストール）
 4. Python環境構築２（conda コマンドによる仮想環境作成、追加パッケージのインストール）
 5. Python環境構築３（Jupyter Labの動作確認）
 6. （必要に応じて）ParaView環境構築
 7. （必要に応じて）LaTeX環境構築
 8. （必要に応じて）Spack環境構築


## １．WSLのインストール
PowerShellを「管理者として実行」します。
![powershell_admin](https://user-images.githubusercontent.com/61172338/154175887-e10be458-eb37-40f6-a867-62c24922e033.png)

続いて、
```
wsl --install
```
のコマンドでWSLがインストールされます。その後、メッセージに従いPCを再起動します。
![wsl_install](https://user-images.githubusercontent.com/61172338/154174890-4cf707a8-1df8-43b9-b542-984ac824ca8c.png)
※`wsl --install`コマンドは、Windows 10 バージョン 2004 以降 (ビルド 19041 以降) または Windows 11を使用していることが前提になります。
※PowerShellはデフォルトではバージョン5系が入っているかもしれません。`Get-Host`コマンドで確認できます。もし上記行程に不具合があるようなら最新のPowerShell 7をインストールして試してみてください。

PCを再起動すると、自動的にWSL(Ubuntu)のターミナルが起動しているかもしれません。指示に従いユーザー名とパスワードを設定します。設定が完了したら`exit`で終了します。
![ubuntu_first](https://user-images.githubusercontent.com/61172338/154175313-2416101f-ff59-4b3f-b094-41d9b41de355.png)

以降、WSLを起動するには、WindowsのUbuntuというアプリを起動してください。
![ubuntu2](https://user-images.githubusercontent.com/61172338/154175952-2a55508a-4497-48fe-a7b2-d543a9466519.png)

#### ターミナルの設定（正確にはWindowsコンソールの設定）
WSLを起動すると、デフォルトではWindowsコンソールというターミナルで開きます。Windowsコンソールはそのままではコピー＆ペーストができません。有効にするには、[タイトルバーを右クリック] - [プロパティ] と進み、[オプション] - [Ctrl+Shift+C/Vでコピー/貼り付けとして使用する] にチェックを入れます。
![copy_paste_on_wsl1](https://user-images.githubusercontent.com/61172338/154176206-4b04b6a0-37d5-44c1-86fe-c971ccdf873a.png)
![copy_paste_on_wsl2](https://user-images.githubusercontent.com/61172338/154176400-c15f2cab-828f-4798-909c-16e9b3344915.png)
※Windows 11であれば、既定のターミナルをWindows Terminalに変更することもできます。コピー＆ペーストもできます。代わりに、ホームディレクトリの設定をし直す必要があるでしょう。
※VS Codeも使いこなすと便利（後述するJupyterの動作がサポートされているので、Webブラウザ不要でVS Codeに一本化できる）ですが、これはこれでいろいろ設定が必要です。

#### explorer.exe
WSL固有のコマンドとして、explorer.exe がある。これは、WSL上のディレクトリをWindowsのエクスプローラーで表示するもので、WSL上で開発したコードや出力データを手元に持ってくるときに重宝する。使い方は、
```
explorer.exe （ディレクトリ名）
```
![explorer](https://user-images.githubusercontent.com/61172338/154176825-9634a241-b821-44c2-9661-5a199c8eea42.png)
Windowsから見ると、WSLのホームディレクトリのパスは \\wsl.localhost\Ubuntu\home\（ユーザー名）となる。
逆に、WSLから見ると、Windowsファイルシステムは /mnt/ 以下に見える。例えば、Cドライブは /mnt/c/ 。



## ２．Fortranなどの環境構築（apt コマンド）
WSLを起動し、ターミナル上でパッケージのアップデート・インストールを行う。root権限で実行する必要があるので "sudo" を apt コマンドの前につける。apt コマンドは、Debian系Linuxのパッケージ管理用コマンドで、パッケージ間の依存性解決・ダウンロード・インストールを自動で行ってくれる。
※apt がうまく動作しない場合、セキュリティソフトの設定の問題の場合がある。セキュリティソフトを最新にアップデートするなどの対処を試してみる。
```
sudo apt update    # 更新プログラムの確認（途中、WSLのパスワードを聞かれる）
sudo apt upgrade   # 更新プログラムのインストール（途中、Do you want to continue?には y と答える）
```
![apt_upgrade](https://user-images.githubusercontent.com/61172338/154177258-178a9695-5e3e-4a4b-9446-37dd80606c4c.png)
これで、既存パッケージ群のアップデート完了。次に、gfortran, gnuplot, make, imagemagick, wget をインストールする。
```
sudo apt install gfortran gnuplot make imagemagick wget
```
適切にインストールされていれば、`which gfortran` などとコマンドの場所を確認すると、 /usr/bin/gfortran と返答が返ってくる。また、gnuplotを起動して plot x など入力し、ちゃんと描画できるか確認しておく。
![gnuplot](https://user-images.githubusercontent.com/61172338/154177349-6503790e-c10a-4a2b-9bd0-a0d4316d41df.png)



## ３．Python環境構築１（Miniconda3のインストール）
https://docs.conda.io/en/latest/  ホームページからもダウンロードできるが、WSL上では wget コマンドでダウンロードしてくる方が手っ取り早い。また、ローカルPCのみならず、P研クラスタや外部スパコンでも環境構築が応用できるように、ホームディレクトリ以下にインストールする。Python環境構築の参考資料：
[スパコンで機械学習（Python環境構築編）東京大学情報基盤センター.pdf](https://github.com/P-Lab-NU/Docs/files/4418782/Python.pdf)

```
cd           # ホームディレクトリに移動
mkdir mylib  # ホームディレクトリ下に mylib/ という各種ソフトウェアインストール用の場所を確保。
cd mylib/    # ~/mylib/ に移動。
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh    # Linux用Miniconda3インストーラをダウンロード。
chmod +x Miniconda3-latest-Linux-x86_64.sh    # インストーラに実行権限を付与。
./Miniconda3-latest-Linux-x86_64.sh -p ~/mylib/Miniconda3    # ~/mylib/Miniconda3内にインストールを実行。 
```
途中、「ライセンスの承諾?」→yes,「インストール先パスの確認」→間違いなければEnter,「Miniconda3の初期化?」→yes。インストール後、ターミナルを再起動するように指示あり。
![miniconda_install2](https://user-images.githubusercontent.com/61172338/154178768-f03516e1-e9ea-4a23-9426-dd6fb2e42d69.png)
ターミナルを再起動すると、bashのプロンプトの前に (base) という表示が追加されていればインストールできている。
![miniconda_install3](https://user-images.githubusercontent.com/61172338/154178164-af52980c-bf79-40a8-ac69-a910c5a739a0.png)

#### Miniconda3 の設定
デフォルトでは、Pythonの様々なパッケージをAnacondaのdefaultsチャネルからインストールが行われるが、Anacondaは有償化の動きがあるため、デフォルトのチャネルをconda-forgeに変更しておく。
```
conda config --add channels conda-forge
conda config --remove channels defaults
```
適切に設定できたかは`conda config --get channels`で確認できる。
![conda_channels](https://user-images.githubusercontent.com/61172338/154179307-579b97f9-f5ee-47fa-b7e3-c1bae2e6c8f6.png)
さらに、conda本体と、既存パッケージのアップデートを行っておく。
```
conda update conda
conda update --all
```


## ４．Python環境構築２（conda コマンドによる仮想環境作成、追加パッケージのインストール）
Miniconda3はAnaconda3の最小パッケージ群なので、必要なパッケージを conda コマンドにより追加する。ただし、Pythonの環境設定は依存関係が複雑でこじれると厄介なので、いつでもきれいにできるように仮想環境を作成してその中で開発環境を構築する。

conda コマンドの使い方は付属のヘルプ conda -h や conda create -h などをみれば詳しい。仮想環境周りの典型的なコマンドをいくつか載せておく。

| コマンド | 説明 |
| --- | --- |
| conda info -e | 全仮想環境名を表示。|
| conda create -n (仮想環境名) (パッケージ名)  | 指定パッケージをインストールした新規仮想環境を作成。|
| conda remove -n (仮想環境名) --all | 仮想環境を丸ごと削除。|
| conda activate (仮想環境名)  | 指定仮想環境を有効化。|
| conda deactivate | 仮想環境を無効化。(base) に戻る。|

以下では仮想環境 (pken) を作成して、そこに jupyterlab, numpy, scipy, matplotlib を追加する。
```
conda create -n pken jupyterlab numpy scipy matplotlib    # 仮想環境 (pken) 作成
conda activate pken    # (pken) を有効化。
```
![conda_activate](https://user-images.githubusercontent.com/61172338/154180176-2740195d-05e9-4840-8489-716f106109b4.png)

仮想環境 (pken) を有効化すると、プロンプトの前の表示が (base) から (pken) に変わる。さらに、numpyを使った計算やmatplotlibで描画できるか試してみよう。`python`を起動して、以下の簡単なスクリプトを入力してみる。
```
import matplotlib.pyplot as plt
import numpy as np
x=np.linspace(0,10,100)
y=np.sin(x)
plt.scatter(x,y)
plt.show()
```
![python_plot](https://user-images.githubusercontent.com/61172338/154180543-e1eeb01b-397a-4af5-aa05-ca8f97e83dba.png)

#### 自動 activate
ターミナルを起動する度に手動で仮想環境 (pken) を有効化するのが面倒な人は、シェル環境設定ファイル ~/.bashrc の末尾に `conda activate pken` と書き足し、保存しておく。
![bashrc](https://user-images.githubusercontent.com/61172338/154182326-d1800b22-bfeb-4e4e-8084-93775f2aa196.png)

#### 追加パッケージのインストール
さらに、パッケージを追加する場合は、大概は
```
conda intall (パッケージ名)
```
でよいが、conda-forge以外の配布先からでないとインストールできないパッケージもたまにある`conda install -c (チャネル名) (パッケージ名)`。また、Anaconda Cloud  https://anaconda.org/  でパッケージ名を検索すれば、インストール方法が出てくる。P研の研究周辺で必要に応じてインストールするパッケージは以下の通り。
```
conda install dask netcdf4 xarray             # NetCDFファイルの読み込みに。
conda install f90nml                          # Fortran90のnamelistファイルの読み込みに。
conda install pyevtk                          # VTKファイルの書き出しに。
conda install networkx pygraphviz             # ネットワーク可視化に。
conda install scikit-learn tensorflow keras   # ニューラルネットワークモデルの構築に。
```



## ５．Python環境構築３（Jupyter Labの動作確認）
Jupyter Lab はWebブラウザ上で動作するPythonの対話型実行環境です。

【便利な点】
- 解析プログラムを作る際に、コードの一部分だけ実行することが可能。
- ノートブックの形で、途中解析結果を確認したり、Markdownでメモを残したりできるので、コード開発に便利。

【不便な点】
- 試行錯誤の経過を覚えているので、消したつもりの変数が残ったまま作業していたりする。後になって、コードを動かし直したら、変数が定義されてなかったり。
→【対応策】たまにコード全体を再実行して検証。再起動またはメニューバーの [Kernel] - [Restart Kernel] を利用。
- ある程度解析コードが定型化してきたら、大量処理をするのはノートブック( .ipynbファイル)ではなく、スクリプト( .pyファイル)の方が便利。
→【対応策】一時的な対話的処理や解析コード開発段階はJupyter Labのノートブックを利用し、必要に応じてスクリプト化。コマンドライン上で、`jupyter nbconvert --to python (ノートブック名).ipynb`

#### Jupyter Lab の設定
通常、`jupyter lab` と打ち込むとWebブラウザが起動し、Jupyter Lab の環境が表示されるのですが、今回のWSL環境中では、jupyterlabはWSL(Unix環境)上にインストールされているのに、WebブラウザはWindows上にあるために、そのままではうまく動作せず、少しだけ設定変更が必要です。
```
jupyter lab --generate-config
```
コマンドにより、設定ファイル ~/.jupyter/jupyter_lab_config.py を作成し、テキストエディタで開きます。
![jupyterlab_config](https://user-images.githubusercontent.com/61172338/154184681-de7e3728-f688-4486-b763-01931ff28900.png)
下部の方（1004行目くらい）に、#c.ServerApp.use_redirect_file = True というコメントがあるので、このコメント#を外し、さらにFalseに変更します。
![jupyterlab_config2](https://user-images.githubusercontent.com/61172338/154184792-72f04355-c4e1-439c-92a5-ef31300023c4.png)
設定は以上です。

#### Jupyter Lab の起動
```
jupyter lab
```
WSLターミナル上でJupyter Labのサーバが立ち上がり、別途Windows側のWebブラウザが開いてJupyter Labの環境が表示されるはずです。
![jupyterlab](https://user-images.githubusercontent.com/61172338/154189881-7d0583f5-8031-42b9-9182-03fcf9777024.png)
Jupyter の利用を終了するには、Webブラウザを閉じただけだと、WSL上のサーバが起動し続けています（ですので、同じアドレスにアクセスすれば作業再開できます）。Jupyter上部タブ [FIle] - [Shut Down] とするか、または、ターミナル上で [Cntr + c] を押した後 [y] でJupyterサーバをシャットダウンできます。
![jupyter_interupt](https://user-images.githubusercontent.com/61172338/154426034-80a19311-ac31-4da0-a559-b4977ba61110.png)

#### 外部スパコンでの Jupyter Lab の利用
上述のように、Jupyter Labのサーバと表示するWebブラウザは切り離されています。外部スパコンで Jupyter Lab を利用する場合、(i) リモートデスクトップ接続（プラズマシミュレータ可視化処理サーバなど）、または、(ii) SSH ポートフォワーディングを利用し、Jupyter Labのサーバはスパコン上で起動し、ローカルのWebブラウザに表示する、のいずれかになるかと思います。(ii)の方法については、関連する [Issue #55 外部スパコンにおける Jupyter Lab の利用：SSHポートフォワーディング](55) を参照ください。



## ６．（必要に応じて）ParaView環境構築
https://www.paraview.org/  からWSLにダウンロード・インストールで出来ると思いますが、WSL上でのParaView利用はまだ試していません。やってみた人、情報求む。
※少なくとも、WindowsからWSL内のファイルにアクセスしたり、逆にWSLからWindows上のファイルにアクセスしたりすると遅くなるので、Windows用Paraviewをインストールして使う場合は、ファイルもWindows側に置いてからアクセスするようにする。



## ７．（必要に応じて）LaTeX環境構築
WSL上でもLaTeXを使いたい場合（GKVコードのfig_stdoutとか）。常にWindows側でしかTeX文書を編集しない場合はインストール不要。
~~~
sudo apt install texlive-lang-cjk   # 中日韓語版TeX Live → platex, dvipdfm コマンドが使えるようになる。
sudo apt install texlive-fonts-recommended texlive-fonts-extra    # TeX 用拡張フォント
sudo apt install evince    # PDFビューア（もしWSL上になければ）
~~~



## ８．（必要に応じて）Spack環境構築
SpackはLawrence Livermore National Laboratoryで開発されているスパコン向けのパッケージ管理ツールで、各自のローカル環境下に様々な数値計算用パッケージをインストールして使用することができます。基本的にすべてソースからbuildするようなので、ちょっと時間はかかります。並列計算周りは Spack に一本化すると、以下のローカルのspackディレクトリを削除するだけで完全消去可能なので、環境が汚れなくてよさそう。
[https://spack.readthedocs.io/en/latest/](https://spack.readthedocs.io/en/latest/)  
※少し試してみた限り、環境によってコンパイルが中断されてしまったり、まだ使い方には癖がありそうなので、そのうち別のIssueにまとめたいと思います。




### 蛇足
※最新WSL環境構築の便利さ（2022年）
[Issue #67 Windowsの計算環境構築：MobaXterm+WSL (2021年版)](67)で説明していた通り、MobaXtermというアプリをターミナル兼X serverとして利用してきて、それでもCygwin時代よりはずいぶん改善されたわけだが、どうせならMicrosoftのみで閉じた環境の方が今後の開発・サポートも安心できるのになと思っていた。最新のWSL2ではWSL上でGUIアプリを起動すると、CBL-MarinerというLinuxディストリビューションが背後で起動し、X serverなどの必要な機能を提供してくれるようになった。このため、別途X server用アプリを用意する必要がなくなり、晴れてWSLのみで独立した環境構築が可能になった。`jupyter lab`コマンドだけでシームレスにJupyterが立ち上がるようになったのもすっきり。

※強いて言えば、MobaXtermはターミナルと同時にリモートファイルのツリー表示・ファイル転送機能を備えていて、ちょっとしたファイルを送受信するのに便利に利用していた（なぜか速度が遅いので、大量・大容量ファイルの転送の際にはターミナルから`scp`や`rsync`コマンドで送受信していたが）。別途WinSCPとか使えば事足りる話ですが、P研クラスタや外部スパコンなど接続先が10か所超えてくると、デスクトップPC・ノートPC両方でWSLとWinSCPのSSH設定を維持するのが地味につらい。
