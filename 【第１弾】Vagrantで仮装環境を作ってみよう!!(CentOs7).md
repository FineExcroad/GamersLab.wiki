### 0.そもそも仮装環境ってなに？
仮装環境は、パソコンの中にもう一つパソコンがあるイメージ！<br>
ゲームのエミュレーターをパソコンで起動しているような感じです！<br>
windowsの人もmacの人も同じように開発ができるようになるから！<br>
まずはその仮装環境（エミュレータ）を導入しちゃおうという感じ！<br>

### 1.自分のパソコンにディレクトリ（フォルダ）を作ってみよう!!
> 好きな場所にわかりやすい名前でディレクトリを作ってみる！ <br>
> コマンドラインでやる方は　　<br>
> $cd 好きなディレクトリ名　<br>
> $mkdir centOs7<br>

### 2.仮装環境の基礎となるvagrant boxを自分のパソコンに追加しよう
まずはvagrantをパソコンにインストール!!!windowsの人はWindows版をMacの人はMac版を！！（どういうものかはあまり気にしなくていいたよ！）<Br>
https://www.vagrantup.com/downloads.html<Br>
virtualboxをパソコンにインストール（どういうものかは、後でゆっくり教えるたよ！）<Br>
https://www.virtualbox.org/wiki/Downloads<Br>
<Br>
ベースとなるOSの設定を読み込む(今回はcentos7)<Br>
> $cd centOs7(さっき作ったディレクトリ）<Br>
> $vagrant box add centos7 https://f0fff3908f081cb6461b407be80daf97f07ac418.googledrive.com/host/0BwtuV7VyVTSkUG1PM3pCeDJ4dVE/centos7.box
上の二行一緒にコピーしてOK!<Br>

### 確認方法
>$vagrant box list <Br>
>centos7 (virtualbox, 0) ←こんな感じで出たらたぶんOK



