The docker container for opensource COBOL 4j is available.

```bash
docker pull opensourcecobol/opensourcecobol4j:1.0.0
```

Execute the following commands in order to run the "Hello World" COBOL program.

``` bash
# Move to the sample directory
$ cd /root/cobol_sample

# Translate COBOL to Java and compile the Java source file.
$ cobc -m HELLO.cbl

# The cobc compiler produces HELLO.java and HELLO.class
$ ls
HELLO.cbl  HELLO.class  HELLO.java

# Run "Hello World"
$ java HELLO
HELLO WORLD!
```