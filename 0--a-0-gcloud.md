
-----------------------------------------------------------------------
gcloud auth login

gsutil mb -b on -l us-west1 gs://bucket_sm1/

gsutil cp retina.tar gs://bucket_sm1/data
-----------------------------------------------------------------------

SSH OS로그인 이전


w720899@tensorflow-2-1-20200806-071256:/home/jupyter/lab1$ pwd
/home/jupyter/lab1

gsutil cp -l us-west1 gs://bucket_sm1/data/* .



gsutil tool 을 살펴보십시오. cp 명령을 -R (재귀) 및 -m (멀티 스레딩) 옵션.
gsutil -m cp -R gs://bucket_sm1 .



@@ [MS 윈도우 에는 "를 사용해야 함]
curl -X POST -F image=@skin_c0_20130228_151548a.jpg -F "model_type=0"  "http://34.105.94.255:5000/predict"
curl -X POST -F image=@tooth_c0.jpg -F "model_type=1"  "http://34.105.94.255:5000/predict"



conda info --envs
conda activate p36tf115
cd /home/w720899/lab1/flask/simple-keras-rest-api
python 0run_keras_server7.py &

