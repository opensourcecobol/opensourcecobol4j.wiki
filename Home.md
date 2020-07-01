Welcome to the opensourcecobol4j wiki!

# 単純なインストール手順

### 必要なソフトウェアをインストール
```
dnf install -y gcc gcc-devel gcc-c++ make bison flex gmp-devel ncurses-devel java-11-openjdk java-11-openjdk-devel
```
### cobol4jをダウンロードしてインストール
vbisamは必要ないかもしれないが、念のため
```
git clone https://github.com/opensourcecobol/opensourcecobol4j
cd opensourcecobol4j/vbisam
./configure --prefix=/usr/
make install
cd ../
./configure --prefix=/usr/ --with-vbisam
make install
```
### BerkleyDBJavaEditionをダウンロード

### .bashrcでlibcobj/binとBerkleyDBJavaeditionのjarファイルをCLASSPATHに追加

例)

```
export CLASSPATH="$CLASSPATH":/root/deepimpact/libcobj/bin
export CLASSPATH="$CLASSPATH":'/root/BerkleyDBJavaEdition/je-7.5.11/lib/je-7.5.11.jar
```