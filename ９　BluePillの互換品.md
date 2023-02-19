BluePillに載っているMCUは正規品であればSTM32f103C8T6であるが、安価な中華製のBluePillのコピー品を購入した場合、\
シルク表示は正規品の名前でも互換品のMCUである場合が多い。互換品でも性能的には問題ないが、MCUのチップIDが違うため\
デバッグ機能が使えない。この問題を回避するPlatformIOを使った方法を以下に説明する。

PlatformIOのデバッグ機能の部分は「OpenOCD」であり、MCUのチップIDをチェックしている個所のIDを変更する。

**VscodeでPlatformIOを拡張機能からインストールした時点ではOpenOCDのパッケージはインストールされていない。**\
**→PlatformIOのデバッグ機能を初めて起動した時にデバッグに必要なOpenOCDのパッケージがインストールされる。**\
  したがって、エラーで止まることが分かっていても互換品のBluePillを繋いでデバッグ機能を一度は立ち上げる必要がある。\
　その上で以下の処理を行うこと。

このOpenOCDパケージの中にMCUチップIDをチェックしている個所があるのでその部分を変更する。
Windowsの場合ディレクトリは、

C:\Users\ユーザ名\\.platformio\packages\tool-openocd\scripts\target\
この中にある「stm32f1x.cfg」を探して、エディターで開く。

![MCUChipID](https://user-images.githubusercontent.com/125327658/219947754-57e7cca8-d1cd-46a9-bad4-c436d657313d.jpg)

赤線で囲った部分が修正後の状態で、正規MCUチップIDの「0x1ba01477」→　互換MCUチップID「0x2ba01477」に変更。\
この変更で、互換MCUチップのBluePillに対する書き込み・デバッグが可能となるが、正規品の場合は元に戻す必要はある。

以上

