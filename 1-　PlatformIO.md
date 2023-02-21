# PlatformIOでBluePill(STM32f103c8t6)
  **STM32CubeMX**と**Vscode**の拡張機能であるPlatformIOをBluePillのソフト開発環境として使う場合の構築手順をソフトのインストールから説明する。

## はじめに
STM32マイコンの開発環境としてソフト作成からデバックまでを間違いなく簡単に行うのなら、STマイク\
ロエレクトロニクス社が無料で提供しているSTM32CubeIDEとCubeMXをインストールして使うことを薦める。 \
しかし、巷で安価に出回っているSTM32f103C8T6を載せた評価ボードには、シルクと違う互換MCUが載っている\
ことが往々にしてあり、STM32CubeIDEの場合デバッグ機能が使えない。\
VScodeとPlatformIOを組み合わせであれば、互換MCUもMCUチップIDを互換MCUに合わせて設定を変えれば問題なく\
デッバク機能が動くので、こちらを薦める。\

## １．用意するもの
　　　　ターゲット：BluePill(STM32f103c8t6)、中華製ST-Link V2\

## ２．使用するソフト
         ・stm32CubeMX(stm32マイコンで使用する機能、Pinの設定）\
 　　　　 ・VScode \
　　　  　・PlatformIO(VScodeの拡張機能としてインストール)\
 　　　　 ・Anaconda(python3.x、pipコマンドの実行環境としてインストール) \
　　　  　・pip(Git、stm32pioインストールに必要)\
 　　　　 ・Git(VScodeでのソースコードの履歴管理)\
 　　　　 ・stm32pio(stm32CubeMXで生成したプロジェクトをPlatformIO用にコンバートする)\

## ３．各ソフトのインストール手順
　　　1. stm32CubeMX\
　　　　STマイクロ社のホームページからダウンロードしてインストールする。 \
　　　　 https://www.stmcu.jp/design/sw_dev/pc_soft/52798/

　　　2. VScode\
　　　　インターネット上のmicrosoft製VScodeのインストールイメージをダウンロードしてインストールする。\
　　　　　https://azure.microsoft.com/ja-jp/products/visual-studio-code

　　　3. PlatformIO\
　　　　　VScode上の拡張機能からインストールする。\
　　　　　![PlatformIO](https://user-images.githubusercontent.com/125327658/218907863-c574e484-58ad-47d5-8c2d-0e95be86adee.jpg)\ 

　　　　　https://platformio.org/

　　　4. Pythonの最新版インストール \
　　　　　既にPythonをインストールしている場合は、一度アンインストールしてから再度、\
　　　　　インターネット上から最新版のインストールイメージをダウンロードしてインストールする。\
　　　　　![PyhtonInstall](https://user-images.githubusercontent.com/125327658/220237243-d66b7aec-750e-4b38-9346-1c2892078125.jpg) 


　　　　　https://www.python.org/downloads/

　　　5. pip \
　　　　　DOSプロンプトでpythonを起動して　`pip install pip`　を実行する。\
　　　　　![pip_install](https://user-images.githubusercontent.com/125327658/218913468-76abd0ad-2856-4b5d-864d-a2acc5a227b7.jpg)\

　　　6.　Git\
　　　　　インターネット上でwindows用のGitインストールイメージを探し、ダウンロードしてインストールする。\
　　　　　![Git_install](https://user-images.githubusercontent.com/125327658/218913743-164b570f-383d-48f4-9a62-482dcfba5d0d.jpg)\

　　　　　https://git-scm.com/

　　　7.　stm32pio　\
　　　　　DOSプロンプトでpythonを起動して　`pip install stm32pio`　を実行する。

　　　　　https://github.com/ussserrr/stm32pio

## ４．プログラム作成手順

### 2.1.　TM32MCUの設定
STM32CubeMXで使用する機能とPinを設定する。\
・STM32CubeMXを起動して、新たにプロジェクトを作成する。\
　注意！　**プロジェクトのディレクトリは必ず、Cドライブの中に作ること。USBドライブはダメ。**\
・ProjectManagerタブをクリックしてToolchain/IDEを「STM32CubeIDE」に設定する。\
・マイコンのハードの設定が完了したら、「GENERATE CODE」ボタンをクリックする。
      
### 2.2.  stm32pioでプロジェクト変換
PlatformIOで開発できるようにstm32pioでプロジェクトを変換する。\
・事前準備として、platformIO.exeのディレクトリPATHとstm32pio.exeのディレクトリPATHを以下の手順で\
　windowsの環境変数に登録する。\
　platformIO.exeのディレクトリPATH：C:\Users\isaji\.platformio\penv\Scripts\　\
　Pyhton3.9の場合は、stm32pio.exeのディレクトリPATHは：C:\Users\isaji\AppData\Roaming\Python\Python39\Scripts\　\
　python3.11の場合、 stm32pio.exeのディレクトリPATHは：C:\Users\isaji\AppData\Local\Programs\Python\Python311\Scripts\　\
  pythonは使用しているバージョンによってディレクトリが異なる。また、pythonは新しいバージョンをインストールしても\
　古いバージョンが残っており非常に管理しにくい状態になるので新しいバージョンをインストールする前に古いバージョンの\
　pythonを全てアンインストールして新しいバージョンをインストールして使うことを薦める。\
　windowsの「システム」から「設定」→「詳細情報」画面で環境変数を開いて、PATHの項目に新規登録で\
　上記のPATHをペーストする。\
　環境変数は一度設定すれば、次からは設定の必要はない。
　![環境変数設定](https://user-images.githubusercontent.com/125327658/218742299-cb124764-44e2-4b9b-97a3-4986ec502244.jpg)

・Anaconda Promptを立ち上げる。次に変換する対象のプロジェクトのディレクトリに移動する。\
　例：　> `cd C:\Users\isaji\Documents\PlatformIO\Projects\adc1\`

・stm32pioを以下のようにして実行する。\

 `stm32pio new -d C:\Users\isaji\Documents\PlatformIO\Projects\adc1\ -b bluepill_f103c8 --start-editor=code --with-build`

　ディレクトリPATHとCPUの名称(bluepill_f103c8)はプロジェクトファイルのPATHと対象のマイコンに合わせること。\
　マイコンの形式はPlatformIOのプロジェクトページに登録されているので、以下を参照すると良い。\
　https://docs.platformio.org/en/latest/boards/index.html

　![stm32pio実行画面](https://user-images.githubusercontent.com/125327658/218748871-70c931f9-1f8e-4ae8-bd4b-457f7bcd2669.jpg)

　　　　プロジェクトのコンバートが正常に行われれるとVScodeが立ち上がる。\
　　　　![image](https://user-images.githubusercontent.com/125327658/218749382-4db328fa-b65c-4777-b9b4-f88b89ad1e59.png)

　　　以上でソフト作成準備が完了。



