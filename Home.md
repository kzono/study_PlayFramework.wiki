Welcome to the study_PlayFramework wiki!
# Play Framework とは
Scala 用 Web Application Framework の一つらしい。core な部分は Scala で書かれているらしい。



## Scala関連
scala のビルドツールは sbt というらしい。~~~scala の処理系をインストールするには、まず sbt をインストールして、sbt を使って処理系をインストールするものらしい。~~~
### sbt のインストール
```
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install sbt
```
install 後、sbt のバージョンを以下のコマンドで確認できる。
```
kzono@kzono-VirtualBox:$ sbt sbtVersion
[warn] No sbt.version set in project/build.properties, base directory: /mnt/disk3/workArea/projects/study_PlayFramework
[info] Set current project to study_playframework (in build file:/mnt/disk3/workArea/projects/study_PlayFramework/)
[info] 1.0.1
```
### scala のインストール
次に、~~~sbtを使って~~~ scala の処理系をインストールする。
[Scala download](http://www.scala-lang.org/download/) から最新のもの（2017/09/14 時点で 2.12.3)をダウンロードし、インストールする。
```
$ sudo dpkg -i scala-2.12.3.deb
$ scala -version
Scala code runner version 2.11.6 -- Copyright 2002-2013, LAMP/EPFL
```

### 参考URL
 * [Linux への sbt のインストール](http://www.scala-sbt.org/0.13/docs/ja/Installing-sbt-on-Linux.html)
