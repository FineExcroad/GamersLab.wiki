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
ベースとなるOSの設定を外部から落としてくる(今回はcentos7)<Br>
```python
$cd centOs7(さっき作ったディレクトリ）<Br>
$vagrant box add centos7 https://f0fff3908f081cb6461b407be80daf97f07ac418.googledrive.com/host/0BwtuV7VyVTSkUG1PM3pCeDJ4dVE/centos7.box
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
>$vagrant init centos7
このコマンドを打つとVagrantファイルが作成されている<Br>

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