# はじめに
STM32CubeIDEは、STマイクロエレクトロニクス社の製造するSTM32シリーズマイコンのソフトウェア開発ソフトです。
Stm32CubeMXと連携しており、自社製のC言語I/Oライブラリ（HAL）をサポートした、エディタ、コンパイラ、デバッガ\
が一つになったソフトで、無料のソフトです。
![image](https://user-images.githubusercontent.com/125327658/218925561-21be6626-6961-4dba-9d04-c1b91712be1f.png)


# インストール方法
STマイクロエレクトロニクス社のホームページからインストールイメージをダウンロードしてインストールします。
インストールに関して特に難しい点はありません。JAVAベースのソフトなのでJAVAのランタイムをインストールする必要があるかもしれません。

# 使用方法 
STM32CubeIDEを起動する前にこれから新規に作成していくプロジェクトファイルを格納するワークエリア（ディレクトリフォルダ）を作成する。

プロジェクトファイルとは：C言語で組込マイコン用のソフトを作る場合、自分の作成するmain.c以外に数多いライブラリファイルや定義ファイルも含めたディレクトリフォルダを指す。

![プロジェクトファイル](https://user-images.githubusercontent.com/125327658/218927530-570d3135-5937-4245-9d71-e226ea93279a.jpg)

マイコンの初期設定はCubeMXで設定し、その内容はコードを生成した時にすべてC言語になってプロジェクトファイルに組まれているので、ユーザーはCore　＞　Src　＞main.c
にユーザーコードを記述する。\

![ファイルの説明](https://user-images.githubusercontent.com/125327658/218944918-e7d93b25-c21e-4f5a-906a-a24560b55f63.jpg)\

注意点：**CubeIDEとPlatformIOではユーザーコードを記述するディレクトリが違うので注意すること。**

![PlatoformIO説明１](https://user-images.githubusercontent.com/125327658/218949333-8afb7f0a-9cfd-428a-a04d-7d0dd457c408.jpg)


# プログラムの作成手順
　　・main.cにユーザーコードを書き込む\
　　・プログラムのビルド\
　　・デバッガーの起動\
     デバッガーの構成にて、ST-Link（ST-Link　GDB　server）を指定（デフォルト）。Reset behaviourは Software system resetを選択する。\
　　　
![CubeIDEデバッグ構成](https://user-images.githubusercontent.com/125327658/218956310-31965d86-e3d2-47b7-a187-9cdb5fdbc79b.jpg)

