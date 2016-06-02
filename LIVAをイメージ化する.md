LIVAにUSBで外付けDVDをつなげてArch Linuxを起動してパーティション作成とフォーマットして、USBメモリからBOOTとSYSTEMにファイルをコピーする

* 前準備  
[archlinux-yyyy.mm.dd-dual.iso](http://mirrors.abscission.net/archlinux/iso/)をダウンロードしてDVDに書込む  
例えば、2016.06.01/ をクリックして「archlinux-2016.01.01-dual.iso」をダウンロードする  
※Arch Linuxを仕様するのは軽量なので起動が早くUSBメモリーの名称が依存しないメリットがある  

* カーネルとユーザーランドのデータをUSBに用意する  
gihhun からLIVA_image_dataをダウンロードしてUSBのルートにコピーする  
LIVA_image_dataのしたにsystemディレクトリを作成しておく

* SYSTEMにコピーする Proxy_master.tgz を作成してUSBメモリーのLIVA_image_data/systemにコピーする
* SYSTEMにコピーするUnity.tgz を作成してUSBメモリーLIVA_image_data/systemにコピーする


