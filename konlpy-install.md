 jvmpath
http://redcarrot.tistory.com/213
https://konlpy-ko.readthedocs.io/ko/v0.4.3/install/

1) 사전에 Java 1.7+ 이상 버전이 설치되어 있고, JAVA_HOME이 설치되어 있어야 함
Java jdk를 설치하는데 jre설치 경로는 다른 경로가 된다. ㅎ
JRE 경로:  C:\Program Files\Java\jre1.8.0_181\bin\ 
Java jdk : C:\jdk1.8.0_181

http://hyeonstorage.tistory.com/131

2) jpype 패키지를 다운

pip uninstall JPype1-0.6.3-cp35-cp35m-win_amd64.whl
pip uninstall customized_konlpy
pip uninstall konlpy

pip install JPype1-0.6.3-cp35-cp35m-win_amd64.whl
pip install konlpy
pip install customized_konlpy