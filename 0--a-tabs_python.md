
sudo apt-get update && sudo apt-get upgrade


sudo apt-get install python3.7


/cython/_device.c -o build/temp.linux-aarch64-3.6/zmq/backend/cython/_device.o
  zmq/backend/cython/_device.c:4:20: fatal error: Python.h: No such file or directory
  compilation terminated.
  error: command 'aarch64-linux-gnu-gcc' failed with exit status 1
  ----------------------------------------
  ERROR: Failed building wheel for pyzmq



    fatal error: Python.h: No such file or directory  wheel for pyzmq
  compilation terminated.



sudo apt-get 

  sudo apt-get install python3-dev
 sudo apt autoremove python3-dev



sudo apt-get install python3-dev
sudo apt-get install python3.6-dev

sudo apt-get install python3-setuptools
sudo easy_install3 pip



pip3.6 install pyzmq



pip3 install jupyter
pip3 install jupyterlab







------
/cython/_device.c -o build/temp.linux-aarch64-3.6/zmq/backend/cython/_device.o
  zmq/backend/cython/_device.c:4:20: fatal error: Python.h: No such file or directory
  compilation terminated.
  error: command 'aarch64-linux-gnu-gcc' failed with exit status 1
  ----------------------------------------
  ERROR: Failed building wheel for pyzmq


--

sudo apt-get update && sudo apt-get install python3-dev python3-pip build-essential libzmq3-dev   
#pip3 install virtualenv   
#virtualenv -p $(which python3) myenv   
virtualenv -p python3.6 venv3     
source venv3/bin/activate   
pip install pyzmq   
python -c 'import zmq; print(zmq.zmq_version())'   


------------
pip install --upgrade setuptools pip wheel   
sudo ln -sf $( type -P pip ) /usr/bin/pip3      
pip3 install Cython --install-option="--no-cython-compile"    
pip3 install pyzmq     #얘는 에러난다. 왜나는지 모르겟다.    
pip3 install jupyter   

sudo apt-get install python3-pip # default password is "secret"
python3 -m pip install --upgrade setuptools pip wheel


top@localhost:~$ source ./venv2/bin/activate
(venv2) dextop@localhost:~$ 

bash: ./venv2/bin/activate: Permission denied

virtualenv -p python3.6 venv2   
.venv2/bin/activate   

* venv_사용법   
https://zetawiki.com/wiki/Venv_%EC%82%AC%EC%9A%A9%EB%B2%95   
python3.6 -m venv .venv1   
.venv1/bin/activate  

---
sudo rm /usr/bin/python   
sudo update-alternatives --install /usr/bin/python python /usr/bin/python2.7 1   
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.5 2   
sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.6 3   
sudo update-alternatives --config python   


* Ubuntu 16.04에서 Python 3.6 사용하기: @@@@   
https://unipro.tistory.com/237   

python -V  
python3 -V  
python3.6 -V   

* 아래 명령어로 python3.6을 설치 완료했다.   
https://askubuntu.com/questions/1069295/python-3-6-6-to-ubuntu-16-04-1   
sudo add-apt-repository ppa:deadsnakes/ppa      
sudo apt-get update   
sudo apt-get install python3.6   

-----
Ubuntu 16.04  Python 3.6


Python 3.6.6 to Ubuntu 16.04.1? - Ask Ubuntu   
https://askubuntu.com/questions/1069295/python-3-6-6-to-ubuntu-16-04-1   

https://www.linuxondex.com/
linuxondex Ubuntu



sudo add-apt-repository ppa:jonathonf/python-3.6   
sudo apt-get install python3.6   



* 아래 문장을 실행해서 virtualenv 설치를 완료했다.
sudo python3 -m pip uninstall pip && sudo apt install python3-pip --reinstall   

sudo pip3 install virtualenv    
virtualenv -p python3.6 venv   

* 아래 문장을 실행하니 virtualenv 설치가 안된다    
sudo apt-get install python3-pip   


* virtualenv   
https://gist.github.com/frfahim/73c0fad6350332cef7a653bcd762f08d   


https://www.fun25.co.kr/blog/ubuntu-16-04-python3-venv-setup/?category=002
-----------
sudo add-apt-repository ppa:jonathonf/python-3.6   
sudo apt-get install python3.6   
sudo apt-get virtualenv


source ~/venv/bin/activate

* vertualenv
https://m.blog.naver.com/cds0915/221276145307

https://m.blog.naver.com/rlarltjq123/221552571923



