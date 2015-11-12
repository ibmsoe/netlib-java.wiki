git clone https://github.com/ibmsoe/netlib-java.git
cd netlib-java

cd generator
# comment out maven-gpg-plugin
vi pom.xml
mvn clean compile
mvn install

cd ..
# comment out osx-* and win-* modules
vi native_ref/pom.xml
# comment out osx-* and win-* modules
vi native_system/pom.xml
mvn clean compile
mvn install

cd native_system/ppc
mvn clean compile
ldd linux-ppc64le/target/netlib-native_system-linux-ppc64le.so
        linux-vdso64.so.1 =>  (0x00003fffa0cb0000)
        libgfortran.so.3 => /usr/lib/powerpc64le-linux-gnu/libgfortran.so.3 (0x00003fffa0950000)
        libblas.so.3 => /usr/lib/libblas.so.3 (0x00003fffa08b0000)
        liblapack.so.3 => /usr/lib/liblapack.so.3 (0x00003fffa0330000)
        libc.so.6 => /lib/powerpc64le-linux-gnu/libc.so.6 (0x00003fffa0170000)
        libm.so.6 => /lib/powerpc64le-linux-gnu/libm.so.6 (0x00003fffa0090000)
        libgcc_s.so.1 => /lib/powerpc64le-linux-gnu/libgcc_s.so.1 (0x00003fffa0060000)
        /lib64/ld64.so.2 (0x0000000049ca0000)
mvn install

cd ../../all
# comment out non-ppc native dependencies
mvn clean
mvn install

mkdir ~/jars
#  ~/.m2/repository/com/github/fommil/netlib/core/1.1.2/core-1.1.2.jar already in spark-assembly-*.jar
cp ~/.m2/repository/com/github/fommil/jniloader/1.1/jniloader-1.1.jar ~/jars/
cp ~/.m2/repository/com/github/fommil/netlib/native_system-java/1.2-SNAPSHOT/native_system-java-1.2-SNAPSHOT.jar ~/jars
cp ~/.m2/repository/com/github/fommil/netlib/netlib-native_system-linux-ppc64le/1.2-SNAPSHOT/netlib-native_system-linux-ppc64le-1.2-SNAPSHOT-natives.jar ~/jars/

mkdir ~/jars/classes
cd ~/jars/classes
for f in `ls  ../*.jar`; do jar -xf $f; done
rm  -Rf META-INF/

JAVA_TOOL_OPTIONS="$JAVA_TOOL_OPTIONS -Dcom.github.fommil.netlib.NativeSystemBLAS.natives=netlib-native_system-linux-ppc64le.so" bin/spark-shell --driver-class-path=/home/mbrandy/jars/classes

||||| alternative BLAS implementations |||||||

# specify -lessl in place of -lblas and -llapack in linux-ppc64le/pom.xml
mvn clean compile
ldd linux-ppc64le/target/netlib-native_system-linux-ppc64le.so
        linux-vdso64.so.1 =>  (0x00003fffb4c20000)
        libgfortran.so.3 => /usr/lib/powerpc64le-linux-gnu/libgfortran.so.3 (0x00003fffb48c0000)
        libessl.so.1 => /usr/lib/libessl.so.1 (0x00003fffb2680000)
        libc.so.6 => /lib/powerpc64le-linux-gnu/libc.so.6 (0x00003fffb24c0000)
        libm.so.6 => /lib/powerpc64le-linux-gnu/libm.so.6 (0x00003fffb23e0000)
        libgcc_s.so.1 => /lib/powerpc64le-linux-gnu/libgcc_s.so.1 (0x00003fffb23b0000)
        /lib64/ld64.so.2 (0x00000000557f0000)

# specify -lopenblas in place of -lblas and -llapack linux-ppc64le/pom.xml
#          -L<library_path_to_libopenblas>
mvn clean compile
LD_LIBRARY_PATH=$HOME/lib/netlib_openblas ldd ~/lib/netlib_openblas/netlib-native_system-linux-ppc64le.so
        linux-vdso64.so.1 =>  (0x00003fff894a0000)
        libgfortran.so.3 => /usr/lib/powerpc64le-linux-gnu/libgfortran.so.3 (0x00003fff890f0000)
        libopenblas.so.0 => /home/mbrandy/lib/netlib_openblas/libopenblas.so.0 (0x00003fff885d0000)
        libc.so.6 => /lib/powerpc64le-linux-gnu/libc.so.6 (0x00003fff88410000)
        libm.so.6 => /lib/powerpc64le-linux-gnu/libm.so.6 (0x00003fff88330000)
        libgcc_s.so.1 => /lib/powerpc64le-linux-gnu/libgcc_s.so.1 (0x00003fff88300000)
        libpthread.so.0 => /lib/powerpc64le-linux-gnu/libpthread.so.0 (0x00003fff882d0000)
        /lib64/ld64.so.2 (0x000000004e090000)
