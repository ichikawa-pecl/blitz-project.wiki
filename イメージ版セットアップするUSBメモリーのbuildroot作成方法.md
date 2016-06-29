 - buildrootを初めて行う場合

[buildroot本体](https://buildroot.org/download.html)をダウンロードして展開する

make時に必要なツールをインストール

```
sudo apt-get install build-essential
sudo apt-get install libncurses5-dev
sudo apt-get install mercurial
sudo apt-get install git
```
※インストールがエラーになる場合は`sudo apt-get update`する

 - 設定ファイルのコピー

[セットアップUSBメモリー用の設定ファイル](https://github.com/LyricSpeaker/LS-Linux/tree/master/create_image_usb/buildroot)をbuildrootの各ディレクトリにコピーする

```
buildrootを展開したディレクトリ
│
├─ configs
│  └─ LS1_usb_defconfig     # ここにコピー
│
├─ board
│  └─ lyricspeaker          # なかったら作成
│      └─ LS1_usb           # ここにディレクトリ毎コピー
│          │  busybox.config
│          │  genimage.cfg
│          │  grub.cfg
│          │  linux-3.13.config
│          │  linux-3.16.config
│          │  linux-3.8.config
│          │  linux-4.4.config
│          │  makeusers
│          │  post-build.sh
│          │  post-image.sh
│          │  readme.txt
│          │  
│          └─ rootfs-overlay
│
```
 - コンフィグの設定

```
make LS1_usb_defconfig
```

 - イメージの作成

```
make
```
※初めてmakeすると3～4時間程かかる（PCの性能による）  
※2回目以降は1～2分ぐらい         （PCの性能による）  
※make cleanの後は40分ぐらい      （PCの性能による）  

 - 以前の設定をクリアする場合

例えば別のコンフィグ設定で使用している環境でイメージ版セットアップUSBメモリーをmakeする場合など

```
make clean
make LS1_usb_defconfig         # 最初の1回だけ必要
make
```
 - できあたっがimageファイル
```
[buildroot展開したディレクトリ]/ output/images
├─ bzImage                   # linuxのイメージファイル
│
└─ efi-part
    ├─ startup.nsh           # UEFIのブート用ファイル
    │
    └─ EFI
        └─ BOOT
            ├─ bootx64.efi   # UEFIのブート用ファイル
            └─ grub.cfg      # UEFIのブート用ファイル
```
