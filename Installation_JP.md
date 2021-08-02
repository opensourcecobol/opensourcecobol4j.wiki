opensource COBOL 4jをインストールしたDockerコンテナを利用できます.

```bash
docker pull opensourcecobol/opensourcecobol4j:1.0.0
```

コンテナ内で以下のコマンドを実行することで,COBOLの"Hello World"プログラムをコンパイル&実行できます。

``` bash
# サンプルプログラムのあるディレクトリに移動
$ cd /root/cobol_sample

# COBOLソースコードをJavaに変換し,そのJavaソースコードをコンパイルする.
$ cobc -m HELLO.cbl

# cobcの実行により,HELLO.javaとHELLO.classが生成される
$ ls
HELLO.cbl  HELLO.class  HELLO.java

# 実行
$ java HELLO
HELLO WORLD!
```