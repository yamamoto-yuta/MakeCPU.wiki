# 環境構築

基本的にこの記事の通り
- [Dockerでuid/gid指定可能かつsudo使用可能なデスクトップ環境を構築する(XRDP編)](https://qiita.com/yama07/items/b905ceff0498e52b00cb)

記事を読んで実際に自分が実行した手順が↓

---

## 1. Dockerイメージ（[yama07/docker-ubuntu-lxde](https://hub.docker.com/r/yama07/docker-ubuntu-lxde)）をpull
- 18.04だと18.04.5だったためVivadoが対応してなかったので16.04にした
> Warning: your are running on a Linux OS that is not officially supported. The supported operating systems are:
>
> Red Hat Enterprise Linux 7.4-7.7, and 8.1.  
> CentOS Linux 7.4-7.7, and 8.1.  
> Ubuntu Linux 16.04.5, 16.04.6, 18.04.1, 18.04.2, 18.04.3, and 18.04.4 LTS.  
> Amazon Linux 2 AL2 LTS.  
> SUSE Enterprise Linux 12.4.  

```
$ docker pull yama07/docker-ubuntu-lxde:ubuntu16.04_ja
```

## 2. `endpoint.sh`を作成する
- [コレ](https://qiita.com/yama07/items/b905ceff0498e52b00cb#dockerfile%E3%81%A8%E3%81%8B)の`endpoint.sh`をコピペすればOK

## 3. コンテナを立ち上げる
```
$ docker-compose up -d
```

## 4. クライアントから接続
- クライアントソフトから接続を行う
- 接続の際にホストのIPを訊かれるので↓のコマンドを打って調べておく
    - 参考：[WSL2のDockerでWebサーバーを立てて、Widnows10のブラウザからアクセスする方法](https://qiita.com/MCK9595/items/ab27b1b50b47021aa423)
```
$ hostname -I
```
