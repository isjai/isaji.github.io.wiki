BluePill(STM32f103c8t6）をST-Linkを使ってデバッグする上で必ず行っておくべき事柄として\
　　　・デバッグワイヤー\
　　　・実行周波数\
がある。PLatformIO、CubeIDE共通の設定でSTM32CubeMXの使い方と併せて以下に手順を説明する。

## １．使用するMCUの選択 

    CubeMXを起動して最初の画面で「ACCESS TO MCU SELECTOR」ボタンをクリックして使用するMCU（マイコン）を指定する画面に移行する。
![CubeMX1](https://user-images.githubusercontent.com/125327658/219229865-fefcb809-2f87-472e-8e6d-1089fa80caec.jpg)\
 
　　次の画面に移ったら、BluePillのMCUである「STM32f103C8T6」を「Commercial Part Number」の枠に入力する。
![CubeMX2](https://user-images.githubusercontent.com/125327658/219233054-79034acc-6228-404c-85bb-efd01d08709b.jpg)

　　入力したコードに対応したMCUが右側の表示されるのでPart Noの項目をクリック。\
![CubeMX3](https://user-images.githubusercontent.com/125327658/219237964-4b94ec81-d650-4a20-8431-acc02c3d8083.jpg)

   画面右上の「Start Project」ボタンをクリックする。\
![CubeMX4](https://user-images.githubusercontent.com/125327658/219243966-c0301fd2-40b7-46af-afce-d9001c2a6417.jpg)

  下記のMCU設定画面が表示される。\
![CubeMX5](https://user-images.githubusercontent.com/125327658/219245973-e92ffaec-60d3-44f4-987d-1f0e046de04b.jpg)


## 2. デバック用設定
## 2.1　デバッグワイヤー
   ST-Linkを使ってステップ実行等のデバック機能を使う場合は、ここで右側のCategoriesから「System Core」＞「SYS」をクリックして\
   真ん中の「Mode」枠にある「Debug」の枠をクリックして「No Debug」を「Serial Wire」に変える。\
![CubeMX6](https://user-images.githubusercontent.com/125327658/219248162-4ed372bc-0d10-42b6-b381-cfc5774ca45d.jpg)

## 2.2　実行周波数
   次に、MCUのクロックスピードをカタログ数値にセットする。手順は右側のCategoriesから「System Core」＞「RCC」をクリック、\
   「High Speed Clock（HSE)」の枠をクリックして「Disable」を「Crystal/Ceramic Resonator」に変える。\
![CubeMX7](https://user-images.githubusercontent.com/125327658/219250301-661c5856-13c9-44bf-9160-c2a5e4a593d9.jpg)

   クロックスピードを変えるのに画面上にある「Clock Configuration」タブをクリックする。\
![CubeMX8](https://user-images.githubusercontent.com/125327658/219251010-8b5ed4fc-478b-460b-82a6-4fadf033f3a7.jpg)

   画面中央にある「HCLK(MHz)」が初期値「8」になっているので「72」を入力してEnterキーを押す。\
![CubeMX9](https://user-images.githubusercontent.com/125327658/219255476-ed766fd3-553f-4fb1-9313-1e5d3ea6c7a5.jpg)

　　以下の表示が出るので「OK」をクリックする。\
![CubeMX10](https://user-images.githubusercontent.com/125327658/219256085-0be08571-795a-4e49-a9ef-f7ad3f06ad9c.jpg)

   変更されると以下の画面になる（HCLKを変更するとMCU全体のクロックを自動的に調整する）。\
![CubeMX11](https://user-images.githubusercontent.com/125327658/219258259-336711df-df69-45e7-9ad4-003a18335a8b.jpg)

   
＞終了　--　以上がデバッグに最低限必要な設定。使用するI/O別の設定はサンプルソフトにて紹介している。