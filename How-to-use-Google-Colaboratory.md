# Google Colaboratory の使い方

https://colab.research.google.com/ のサイトにアクセスすると、Googleの用意した丁寧な説明がありますので、詳しくはそちらを参照してください。  
![image](https://user-images.githubusercontent.com/61172338/196121514-b18a342e-d79a-4b98-aa62-b85c7c929185.png)

以下では、講義に関連した最低限の要素だけピックアップして説明します。

## 基本的な流れ
  1. 【初回のみ】Googleドライブ に Google Colab アプリをインストール。
  2. 解析したいデータを Googleドライブ上にアップロードする。
  3. GoogleドライブからGoogle Colab を起動し、Googleドライブをマウントする。
  4. Googleドライブ上のデータにアクセスし、Python を用いて解析・グラフ描画を行う。

## 1. 【初回のみ】Googleドライブ に Google Colab アプリをインストール。
Googleドライブにログインし、[新規]->[その他]->[アプリを追加]と進み、  
![image](https://user-images.githubusercontent.com/61172338/196129575-50da9007-a31e-4e7d-89ce-e831d2f7bce6.png)  

`Colaboratory`を見つけてインストールする。  
![image](https://user-images.githubusercontent.com/61172338/196129700-694cc249-a576-46f0-8d91-31afd0d69e6e.png)  

## 2. 解析したいデータを Googleドライブ上にアップロードする。
ここでの例では、マイドライブの中に practice というディレクトリを作って、その中に Habble.txt というファイルをアップロードしました。  
![image](https://user-images.githubusercontent.com/61172338/196130582-61584e4f-ae90-4142-b2c7-4cfde6c86c3a.png)  

## 3. GoogleドライブからGoogle Colab を起動し、Googleドライブをマウントする。
Googleドライブ上で、[新規]->[その他]->[Google Colaboratory]を選択すると、Google Colab が起動し、Untitiled0.ipynbというノートブックが開かれる。  

この状態では、まだ Google Colab 側からGoogleドライブ上のファイルが見えていないので、左側に表示されているディレクトリアイコンをクリック。  
![image](https://user-images.githubusercontent.com/61172338/196131569-f1b331fc-6f7f-4353-8381-4617a3cdd8b0.png)  
[ドライブをマウント]というGoogleドライブっぽいアイコンが表示されるのでクリックし、[Googleドライブに接続]を選択すると、  
![image](https://user-images.githubusercontent.com/61172338/196131788-f99e6aeb-61ed-49f1-a724-3338d45be8be.png)  
drive/MyDrive/以下にGoogleドライブ内のファイルが表示される。  
![image](https://user-images.githubusercontent.com/61172338/196133557-4d135a0c-0b08-433b-bdb9-5587d9b3dfb2.png)  
※この例では、Googleドライブ上で[新規]->[その他]->[Google Colaboratory]を選択する際にマイドライブの中の practice ディレクトリを開いた状態で実行したために、新規に開かれたUntitled0.ipynbというノートブックも drive/MyDrive/practice/Untitled0.ipynb という場所に作成されたことが確認できる。


## 4. Googleドライブ上のデータにアクセスし、Python を用いて解析・グラフ描画を行う。
Googleドライブ上のファイルを右クリックすると、[パスをコピー]という選択肢がある。  
![image](https://user-images.githubusercontent.com/61172338/196132770-edba7367-ab54-42fe-8ffa-025e03897673.png)  
この絶対パスを用いて、ファイルをオープンすることができる。  
![image](https://user-images.githubusercontent.com/61172338/196132801-e401d61c-cad4-4af9-b43f-82331b142179.png)  
後は通常通り、Pythonでデータを解析したり、グラフを描画したりする。


## 補足情報
- 通常のJupyter環境であれば、相対パスでファイルを指定することが可能です。しかし、Google Colab では上記の様に絶対パスを用いるのがシンプルかと思います。一応、`cd /content/drive/MyDrive/practice`などとしてJupyterカーネルの参照先ディレクトリを移動すれば、相対パスを利用することも可能です。しかし、シェル操作とPythonコードが混合したノートブックとなってしまうので、純粋なPythonスクリプトとしては機能しなくなってしまいます。
- 手順1のインストール作業は初回だけで十分ですが、手順3のドライブのマウントは一定時間経つと解除されてしまうため、基本的には毎回必要です。
- 手順2では.ipynbファイルを新規作成しましたが、すでにGoogleドライブ上に保存されている.ipynbファイルを開く場合は、Googleドライブ上でダブルクリックするだけでGoogle Colab上で開かれます。


