Boards that use the ESP8266 chip like NodeMCU are not directly supported by Arduino, so we need to install them manually.

We can install the ESP8266 board using the board manager available in the Arduino IDE. Here I will provide instructions on how to install ESP8266-based boards in the Arduino IDE.


**How to Install ESP8266/NodeMCU Board on Arduino IDE**
In this tutorial, I will be using Arduino IDE version 1.8.13.

1.Open Arduino IDE.

2.Open Preferences through the File menu > Preferences or use the shortcut Ctrl + Comma (,).

3.Then in the Additional Boards Manager URLs section, paste the URL below into the available column.

https://arduino.esp8266.com/stable/package_esp8266com_index.json
If you have previously added another board URL, paste the URL ESP8266 below it. Like the picture below.
![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjkTVa5btwQ68yS1jxCfBnAyJQxpwz__8Zn8fZIafLZ5ZMm_pyKDN1KDHDFxn1QkZ3k0ojKi870WQswbKfuQxFCJrQEMrLb0FSVIYzCNTKNg84Y182WhrVxxYdz6E4tVhRK9PGraYJCvkw/s802/Langkah+3+Instalasi+%25281%2529.webp)

4.Then press OK.

5.Then open Boards Manager through Tools > Board > Boards Manager.

6.Then search for the ESP8266 board by typing it in the search field.

7.Click Install and wait until the process is complete. Usually, this will take a little time. Since I already have the ESP8266 board installed in my Arduino IDE, the install button cannot be pressed.

8.If the download and installation process is complete, the ESP8266 board should be labeled Installed.

9.We can check the ESP8266 board through the Tools > Board > ESP8266 Boards menu.

10.Done, now you can program the ESP8266 board like any other Arduino board.
