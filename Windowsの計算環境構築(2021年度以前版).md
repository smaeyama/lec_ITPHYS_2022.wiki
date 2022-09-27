名古屋大学プラズマ理論研究室(P研)の大学院生用に計算環境構築について説明をまとめたものを、情報科学概論Iの受講者向けに再編しました。

***注意***  
- ***情報科学概論では、理学サテライトラボ（A250講義室）の利用を推奨***しています。あくまで自分のPC上でも環境構築してみたいという人向けの参考資料です。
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
 2. MobaXtermのインストール
 3. Cコンパイラなどの環境構築（apt コマンド）
 4. Python環境構築１（Miniconda3のインストール）
 5. Python環境構築２（conda コマンドによる仮想環境作成、追加パッケージのインストール）
 6. Python環境構築３（Jupyter Labの動作確認）
 7. （必要に応じて）LaTeX環境構築



## １．WSLのインストール
※以下は、2021年度以前の古いWSLのインストール方法です（バージョンもWSL2ではなく、WSL1）。うまくいかない場合は、Microsoftのガイドに従った方が良いかもしれません。[WSLのインストール](https://learn.microsoft.com/ja-jp/windows/wsl/install)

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
