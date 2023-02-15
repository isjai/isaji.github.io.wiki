# PlatformIOでBluePill(STM32f103c8t6)
  BluePillのソフトをC言語で作成し、**STM32CubeMX**と**Vscode**の拡張機能であるPlatformIOを使って**bilud、debug**を行う手順をソフトのインストールから説明する。

## １．用意するもの
　　　　ターゲット：BluePill(STM32f103c8t6)、中華製ST-Link V2

## ２．使用するソフト
> 　　　　* stm32CubeMX(stm32マイコンで使用する機能、Pinの設定）

> 　　　　* VScode

>        * PlatformIO(VScodeの拡張機能としてインストール)

> 　　　　* Anaconda(python3.x、pipコマンドの実行環境としてインストール)

>        * pip(Git、stm32pioインストールに必要)

> 　　　　* Git(VScodeでのソースコードの履歴管理)

> 　　　　* stm32pio(stm32CubeMXで生成したプロジェクトをPlatformIO用にコンバートする)

## ３．各ソフトのインストール手順
　　　1. stm32CubeMX

　　　　STマイクロ社のホームページからダウンロードしてインストールする。 

     2. VScode

　　　　インターネット上のmicrosoft製VScodeのインストールイメージをダウンロードしてインストールする。

     3. PlatformIO

       VScode上の拡張機能からインストールする
![PlatformIO](https://user-images.githubusercontent.com/125327658/218907863-c574e484-58ad-47d5-8c2d-0e95be86adee.jpg)


     4. Anaconda

　　　　インターネット上からインストールイメージをダウンロードしてインストールする。
![Screenshot 2023-02-14 at 16-49-59 Anaconda Anaconda Distribution](https://user-images.githubusercontent.com/125327658/218672747-8e898e4f-f05a-41bb-9f16-ecfdf5e5d242.png)

     5. pip 

       Anaconda Promptを起動して”pip install pip”を実行する。
![image](https://user-images.githubusercontent.com/125327658/218673537-3558c2bc-4c7b-4f5e-a8d0-c15734c416a5.png)

    6.　Git

　　　　インターネット上でwindows用のGitインストールイメージを探し、ダウンロードしてインストールする。
![Screenshot 2023-02-14 at 16-57-12 Git](https://user-images.githubusercontent.com/125327658/218674263-b6cfe8a0-2817-4080-ad9a-278d2ee59a31.png)

　　7.　PlatformIO

　　　　Anaconda Prompt上で”pip install stm32pio”を実行する

## ４．使用手順

2.1.　TM32マイコンの設定を行う。STM32CubeMXで使用する機能とPinを設定する。

      STM32CubeMXを起動して、新たにプロジェクトを作成する。
      注意！　**プロジェクトのディレクトリは必ず、Cドライブの中に作ること。USBドライブはダメ。**
      ProjectMaanagerタブをクリックしてToolchain/IDEを「STM32CubeIDE」に設定する。
      マイコンのハードの設定が完了したら、「GENERATE CODE」ボタンをクリックする。
      
2.2.  PlatformIOで開発できるようにstm32pioでプロジェクトを変換する。

　　　事前準備として、platformIO.exeのディレクトリPATHとstm32pio.exeのディレクトリPATHをwindowsの環境変数に登録する。

　　　platformIO.exeのディレクトリPATH：C:\Users\isaji\.platformio\penv\Scripts\
　　　stm32pio.exeのディレクトリPATH：C:\Users\isaji\AppData\Roaming\Python\Python39\Scripts\
　　　windowsの「システム」から「設定」→「詳細情報」画面で環境変数を開いて、PATHの項目に新規登録で上記のPATHをペーストする。
　　　環境変数は一度設定すれば、次からは設定の必要はない。

![環境変数設定](https://user-images.githubusercontent.com/125327658/218742299-cb124764-44e2-4b9b-97a3-4986ec502244.jpg)

　　　Anaconda Promptを立ち上げる。次に変換する対象のプロジェクトのディレクトリに移動する。
　　　例：　> cd C:\Users\isaji\Documents\PlatformIO\Projects\adc1\

　　　stm32pioを以下のようにして実行する。
     stm32pio new -d **C:\Users\isaji\Documents\PlatformIO\Projects\adc1\** -b **bluepill_f103c8** --start-editor=code --with-build
　　　太字の部分はプロジェクトファイルの位置と対象のマイコンによって変える。マイコンの形式はPlatformIOのプロジェクトページに登録されているので、それを参照する。
![stm32pio実行画面](https://user-images.githubusercontent.com/125327658/218748871-70c931f9-1f8e-4ae8-bd4b-457f7bcd2669.jpg)

　　　プロジェクトのコンバートが正常に行えるとVScodeが立ち上がる。
![image](https://user-images.githubusercontent.com/125327658/218749382-4db328fa-b65c-4777-b9b4-f88b89ad1e59.png)

