# Matlab Configuration

## 導入手順

### 1. パスの設定
まず，`vim ~/.zshrc` で
```
DYLD_LIBRARY_PATH=/Applications/MATLAB_R2019b.app/extern/bin/maci64:/Applications/MATLAB_R2019b.app/sys/os/maci64:$DYLD_LIBRARY_PATH
export DYLD_LIBRARY_PATH
export MATLAB_JAVA=/Library/Java/JavaVirtualMachines/jdk10.0.1.jdk/Contents/Home
``` 
を.zshrcに書き加える．

### 2. シェルの再起動
`exec $SHELL -l` で再起動

### 3. Matlabの起動確認
```
cd /Applications/MATLAB_R2019b.app/bin
./matlab
```
でMatlabを起動し，エラーが出ないことを確認(※1)．

また，Matlabのコンソール上で `version -java` により，`MATLAB_JAVA`で指定したバージョンと同じものかを確認(※2)．

※1 2019b では，JDK11以降動作しないので注意( jdk11.0.2.jdk および jdk12.0.1.jdk で確認済み)．

※2 MATLABのアイコンからではなく，ターミナルからの起動で確認すること．

## Reference

* [Configure Your Java Environment](https://jp.mathworks.com/help/compiler_sdk/java/configure-your-java-environment.html)
* [How do I change the Java Virtual Machine (JVM) that MATLAB is using on macOS?](https://jp.mathworks.com/matlabcentral/answers/103056-how-do-i-change-the-java-virtual-machine-jvm-that-matlab-is-using-on-macos)
* [Calling MATLAB from Java](https://jp.mathworks.com/help/matlab/matlab-engine-api-for-java.html?lang=en)
* [Build Java Engine Programs](https://jp.mathworks.com/help/matlab/matlab_external/setup-environment.html?lang=en)