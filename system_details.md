# システム詳細

## TWE-Lite sensor 子機

### 子機ハードウェア
* 電源モジュール (ボタン電池ホルダー CR2032 x 2, 三端子レギュレータ、キャパシタ、コネクタ)
* 基板(コネクタ、動作確認用LED)
* 温度センサー （ADT7410モジュール、コネクタ）
* TWE-Lite-DIP （コネクタ、配線、アンテナ）

電源は CR2032 を2個直列にして、三端子レギュレータで 3.3V に落とす。最初はCR2032直結の3Vで行けるのかなと考えていた。しかしCR2032の放電特性を調べたサイトを参考にすると、3Vを維持出来るのはごくごく最初だけで、2.7Vぐらいまで少しずつ電圧がさがり、以降2.5V ぐらいから急激に電圧が下がるという感じみたいだ。
http://rbs.ta36.com/?p=20398
これに対して、温度センサーADT7410のデータシートを見ると動作保証されている最低電圧は 2.7Vで、つまりCR2032を1個だけ使った場合は、電池を使い切るまえにその終止電圧の手前で動作が不安定になる可能性がある。あともう一つ単純に電池を二個搭載すれば（三端子レギュレータで電圧を落とす際の効率の問題はあるにせよ）その分長持ちして電池交換の頻度を下げることができるのかなという期待。
通常の乾電池（単四）ではなくボタン電池にしたのは子機のサイズを小さくしたかったため。
ただ CR2032 では無線モジュールと温度センサーに必要なだけの起動時電流を流すことができないみたいで、乾電池では（おそらく）不要のキャパシタを電源モジュールへ並列で入れる必要が生じた。このあたりはTWE-Lite の製品の技術情報ページを参考にした。
https://mono-wireless.com/jp/products/TWE-APPS/App_Tag/I2C.html

TWE-Lite製品解説のページ　
http://mono-wireless.com/jp/products/overview/lowpower.html
によるとセンサー類を接続せずに、単に30秒に一度電波を送出する設定で CR2032 は10年以上持つとされている。
これは極端な話として今回のシステムではセンサー ADT7410 を one-shot モード　
http://www.analog.com/media/en/technical-documentation/data-sheets/ADT7410.pdf
で制御して出来るだけ省電力で運用することを目指す。一応期待では電池は数年ぐらい持つものと思っている。

![sensor](images/sensor.jpg)
![sensor](images/sensor02.jpg)

### 子機ソフトウェア
* ファームウェア

TWE-Lite ウェブサイトに載っている無線タグアプリのデバイス用をほぼそのまま使う。
http://mono-wireless.com/jp/products/TWE-APPS/Samp_monitor/mode_ADT7410.html
ADT7410 I2C の制御で one-shot モードで動かせてないところがあったのと、30秒に一回スリープから復帰して温度を計測してデータを送出するさいに LED を一瞬光らせたかったので、そこの箇所を少しだけ修正した.
https://github.com/TakaoKitano/wireless-sensor-network/blob/master/TempMonitor/EndDevice_Input/Source/ProcessEv_ADT7410.c

## TWE-Lite router 中継機

## TWE-Lite parent 親機

## Host PC
