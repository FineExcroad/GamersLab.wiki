下記で書かれているコマンドはMacでの動作になります。<br>
Windowsだと異なるので実際に検索してwindowsだとどのコマンドになるか勉強のために検索してみよう！<br>
ちなみに、このでWindowsだとこんな感じみたいな感じで追記してくれると嬉しいたよ！<br>

### 0.そもそも仮装環境ってなに？
仮装環境は、パソコンの中にもう一つパソコンがあるイメージ！<br>
ゲームのエミュレーターをパソコンで起動しているような感じです！<br>
windowsの人もmacの人も同じように開発ができるようになるから！<br>
まずはその仮装環境（エミュレータ）を導入しちゃおうという感じ！<br>
<br>
補足：ここから下で描かれている $xx xxxx 等の書き込みは、コマンドプロンプトやターミナルで打ち込むものになります。<br>
もし使い方が少し難しい場合は慣れてみるのもいいかもしれません！（検索して実際に使い方を見ていじってみよう！）
<br><br>
### 1.自分のパソコンにディレクトリ（フォルダ）を作ってみよう!!
好きな場所にわかりやすい名前でディレクトリを作ってみる！ <br>
コマンドラインでやる方は　　<br>
```python
$cd 好きなディレクトリ名　<br>
$mkdir centOs7<br>
```
### 2.仮装環境の基礎となるvagrant boxを自分のパソコンに追加しよう
まずはvagrantをパソコンにインストール!!!windowsの人はWindows版をMacの人はMac版を！！（どういうものかはあまり気にしなくていいたよ！）<Br>
https://www.vagrantup.com/downloads.html<Br>
virtualboxをパソコンにインストール（どういうものかは、後でゆっくり教えるたよ！）<Br>
https://www.virtualbox.org/wiki/Downloads<Br>
<Br>
ベースとなるOSの設定は今回独自で作った特別なboxになります！（centos7 mariadb ruby2.2 php7 apache とそれらの設定済み)<Br>
```python
$cd centOs7(さっき作ったディレクトリ）<Br>
$vagrant box add centos7 https://dl.dropboxusercontent.com/content_link/V6a4VULY517m0vOC9vBgq3SBppbdF26u6v9ODfEqFLq8qgJb1cr1umpnWbfrhnxF/file
```

### 確認方法
```python
$vagrant box list <Br>
```
centos7 (virtualbox, 0) ←こんな感じで出たらたぶんOK<Br>

<Br>
### 3.今回使う設定ファイルを選択する
vagrant box listで表示された boxのリストがパソコン内にあるいろんなOSの使える設定ファイルになる<Br>
今回はその中でさっき追加したものを使う（centos7)<Br>
```python
$vagrant init centos7
```
このコマンドを打つと現在のディレクトリにVagrantファイルが作成されている（＄lsと打つと見れるよ！）<Br>

### 4.Vagrantファイルってなんだ！？
んー！？ざっくりで説明すると、これから起動するエミュレータの起動に必要な設定やエミュレータのオプションみたいなもの！
このままだと動かないので、少し動かすようにカスタマイズする必要があったりする！

### 5.Vagrantファイルを編集してみよう!
まずVagrantファイルを開いてみよう！
直接ファイルを開いてもいいんだけど、せっかくだからコマンドラインで開いてみよう！
```python
$vi Vagrantfile
```
そうするとズラッと長い文章が出てきたたよ！(-w-;
ここで汗を書く人もいるかもだけれど、、、まずはこれ！
全て消していいたよ！
そのあと下記をコピペして欲しいたよ！

```python
# -*- mode: ruby -*-
# vi: set ft=ruby :

# Vagrantfile API/syntax version. Don't touch unless you know what you're doing!

VAGRANTFILE_API_VERSION = "2"

Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|

 config.vm.define :test_centos7 do |node|
   node.vm.box = "centos7"
   node.vm.network :public_network, :auto_config => false
   #node.vm.provision :shell, :path => "bootstrap01.sh"
 end

end
     
```

### 6.仮装環境に実際にログインしてみよう！
```python
$vagrant up
```
途中こんな感じで出力されていると思う
```python
   test_centos7: /vagrant => /develop/centos7
Failed to mount folders in Linux guest. This is usually because
the "vboxsf" file system is not available. Please verify that
the guest additions are properly installed in the guest and
can work properly. The command attempted was:

mount -t vboxsf -o uid=`id -u vagrant`,gid=`getent group vagrant | cut -d: -f3` vagrant /vagrant
mount -t vboxsf -o uid=`id -u vagrant`,gid=`id -g vagrant` vagrant /vagrant

The error output from the last command was:

/sbin/mount.vboxsf: mounting failed with the error: No such device
```
だけど気にせずにログイン！
```python
$vagrant ssh
```
そうするとなんとなくログインできたみたいな感じになっていると思う！
```python
Last login: Tue Dec 29 10:24:10 2015 from 10.0.2.2
[vagrant@localhost ~]$ 
```
そしたらさっきの変な赤いメッセージが消えるようにこっちで作業が必要だ！
```python
$sudo /etc/init.d/vboxadd setup
Removing existing VirtualBox non-DKMS kernel modules       [  OK  ]
Building the VirtualBox Guest Additions kernel modules
Building the main Guest Additions module                   [  OK  ]
Building the shared folder support module                  [  OK  ]
Building the OpenGL support module                         [  OK  ]
Doing non-kernel setup of the Guest Additions              [  OK  ]
Starting the VirtualBox Guest Additions                    [  OK  ]
$exit
```
これできっとエラーメッセージが消えるはず！
そのあとに、SSHで接続する用のIPアドレスを設定しよう！これを設定すると、まぁ何かといいので！（詳しくは vagrant ssh接続　でけんさく）
```python
$vagrant ssh-config --host 192.168.33.10
$vagrant halt
$vagrant up
```
すんなり通ったらクリア！
おめでとうございますたよ！これで仮装環境できたたよ！

```python
$ssh 192.168.33.10
$Are you sure you want to continue connecting (yes/no)?yes (yesと書いてエンター）
$root@192.168.33.10's password:vagrant（vagrantと書いてエンター！パスワードはvagrantです！）
[root@localhost ~]# 
```
ログイン完了！

ここまででわからないところがあったら気軽に質問してください！
ここに書いてもいいし、Twitter FineExcroadまで！！