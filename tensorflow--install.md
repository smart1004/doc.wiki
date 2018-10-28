
Anaconda  설치

conda create -n TF9 python=3.5  
activate TF9 : 실행한다   

python -m pip install --upgrade pip   
conda install -c conda-forge tensorflow : 얘로 하면 에러 안난다.   
conda install -c conda-forge keras 
conda install -c conda-forge konlpy  

> ㅁ KoNLPy 설치하기   
JAVA_HOME
Path >> %JAVA_HOME%\bin;
https://zetawiki.com/wiki/%EC%9C%88%EB%8F%84%EC%9A%B0_JAVA_HOME_%ED%99%98%EA%B2%BD%EB%B3%80%EC%88%98_%EC%84%A4%EC%A0%95

https://konlpy-ko.readthedocs.io/ko/v0.4.3/install/#id2

> Unofficial Windows Binaries for Python Extension Packages   
https://www.lfd.uci.edu/~gohlke/pythonlibs/#jpype   

pip install JPype1-0.6.3-cp35-cp35m-win_amd64.whl    

pip install konlpy    

pip install numpy  #새로 까니 되더라
pip install BeautifulSoup

@@@@@@@@@@@

You are using pip version 10.0.1, however version 18.1 is available.
You should consider upgrading via the 'python -m pip install --upgrade pip' command.

pycharm 설치
https://www.jetbrains.com/pycharm/download/#section=windows

ㅇ윈도우 라이버러리 설치
http://pythonkim.tistory.com/m/78

pip install newspaper   <-- 이건 안된다.
pip install newspaper3k

pip install BeautifulSoup4
pip install BeautifulSoup  XXX <-- 이건 안된다.

pip install  keras
pip install sklearn
pip install matplotlib

아나콘다 설치를 잘해라. 에러 난다.
설치는 C:\ProgramFiles 와 같이 해라.
자바에서 C:\Program Files 와 같이 경오레  빈칸있으니 konlpy에서 에러난다

pip install notebook
jupyter notebook
C:\ProgramFiles\Anaconda3\
python -m ipykernel install --user --name TF9 --display-name "Python_TF9"
https://stackoverflow.com/questions/39604271/conda-environments-not-showing-up-in-jupyter-notebook

> Gensim, a framework for fast Vector Space Modelling.
pip install gensim-3.6.0-cp35-cp35m-win_amd64.whl

아나콘다와 파이참을 이용하여 Jupyter notebook 실행하기
https://m.blog.naver.com/PostView.nhn?blogId=anthouse28&logNo=221102899331&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F

(TF) C:\ProgramData\Anaconda3\envs\TF>python.exe -m ipykernel install --user --name TF --display-name "Python_TF"
Installed kernelspec TF in C:\Users\kusun\AppData\Roaming\jupyter\kernels\tf

(TF) C:\ProgramData\Anaconda3\envs\TF>python.exe -m notebook --notebook-dir D:\home

(TF9) C:\ProgramFiles\Anaconda3\envs\TF9\Scripts>jupyter-notebook

pip install absl-py  #경로 에러나서
pip install --upgrade keras
pip install pylint

pip install pygame

pip install customized_konlpy

