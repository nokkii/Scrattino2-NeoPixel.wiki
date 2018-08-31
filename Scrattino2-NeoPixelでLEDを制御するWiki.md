Welcome to the Scrattino2-NeoPixel wiki!

ここを参考にScratch２．０のオフライン版をゲット
https://inouetetsurou.wordpress.com/2016/08/08/scratch-%EF%BC%92%E3%81%AE%E3%82%AA%E3%83%95%E3%83%A9%E3%82%A4%E3%83%B3%E3%82%A2%E3%83%97%E3%83%AA%EF%BC%88scratch%EF%BC%92%E3%82%92%E3%82%A4%E3%83%B3%E3%82%BF%E3%83%BC%E3%83%8D%E3%83%83%E3%83%88/

Scrattino2-NeoPixelはArduinoとScratchの信号を中継するサーバです。
配布しているArduinoのA3ポートにフルカラーLEDがついているので、起動後はA3版をNEOPIXELモードにしてください
https://github.com/nokkii/Scrattino2-NeoPixel/releases

Arduinoに書き込むスケッチは
https://github.com/iamvery/artoo-neopixel/blob/master/firmata/StandardFirmata-NeoPixel.ino
Artoo-NeoPixelの物を使います。一度だけ書き込めばずっと動作するので、お配りしているArduinoに関しては書き込みの必要はありません

Scratchで参考にするスケッチは
https://github.com/nokkii/Scrattino2-NeoPixel/blob/dev/neopixel_support/scrattino2_resources/project/neopixel-sample.sb2
をお使いください

ScratchにLED操作のコマンドだけ追加する場合は
https://github.com/nokkii/Scrattino2-NeoPixel/blob/dev/neopixel_support/scrattino2_resources/extension/scrattino2.s2e
外部ソフトとの通信は隠し機能になっているので、Scratchから、
「Shift」キーを押しながら「ファイル」を選択して「実験的なHTTP拡張を読み込む」から読み込んでください


このページの短縮URL
https://bit.ly/2opthGU