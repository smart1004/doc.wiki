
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
