LIVAにUSB外付けDVDをつなげてArch Linuxを起動してパーティション作成とフォーマットをし、USBメモリからBOOTとSYSTEMパーティションにファイルをコピーする

1. 前準備  
[archlinux-yyyy.mm.dd-dual.iso](http://mirrors.abscission.net/archlinux/iso/)をダウンロードしてDVDに書込む  
例えば、2016.06.01/ をクリックして「archlinux-2016.01.01-dual.iso」をダウンロードする  
※Arch Linuxを使用するのは軽量なので起動が早くUSBメモリの名称が依存しないメリットがある  

2. カーネルとユーザーランドのデータをUSBメモリに用意する  
xxxxxx からLIVA_image_dataをダウンロードしてUSBメモリのルートにコピーする  
LIVA_image_dataのしたに「system」ディレクトリを作成しておく

3. systemにコピーするファイルを作成してUSBメモリのLIVA_image_data/systemにコピーする  
ubuntuで動いている環境下でアーカイブファイルを作成する  
作成するのは /home/lyric ディレクトリで下記アーカイブを作成する
 - Proxy_master.tgz : tgr xxxx
 - Unity.tgz : tgr xxx
 - Fonts_master.tgz : tgr xxxx  
※現在のLIVA_image_dataではFonts_master.tgzがまだ未サポートです。  
　Unity.tgzに含まれてないとダメで、近々に対応予定

4. Arch Linuxを起動する  
LIVAにUSB外付けDVDを接続して電源を入れる（前準備のDVDを入れておく）  
F7キーを押し続けてブートメニューを表示させる  
DVDを選択してDVDから起動する  
しばらくするとArch Linuxが起動する  

5. LIVAのSDDにパーティションを作成してフォーマットとイメージデータを書き込む  
下記コマンドをキーボードから打ち込む  
su  
mkdir /tmp/usb  
mount /dev/sda1 /tmp/usb  
cd /tmp/usb/LIVA_image_data  
./image.sh  
おわったらrebootコマンドで再起動する  
おしまい

### image.sh
このスクリプトは「LIVA-IMAGE.doc」の「２．LIVAイメージ化手順」を行っている  
