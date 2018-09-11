Keras
Pytorch
Deep Reinforcement Learning
TensorFlow
GANs(Generative Adversarial Networks)
scikit-learn



§ AI 분석기능 고도화 
① Auto ML
   - 하이퍼 파라미터 자동 튜닝(최적화) 지원
② Transfer Learning 
   - 최종 Output이 다른 모델을 활용한 전사학습 지원
③ 알고리즘 및 전처리 기능 추가
   - 이미지 분석(classification à detection / segmentation) 다변화
      : f-RCNN, Yolo, FCN8, DeconvNet 등
   - 이미지 전처리(tensorflow à openCV) 다변화
      : f-RCNN, Yolo, FCN8, DeconvNet 등
   - 시계열 전처리(Multiple 다차원), 이미지 병합 등
 ④ VOC 반영 기능 개선
  . 분석 기능 : 다중 이미지 분류 예측, 데이터 학습 등
  . 편의 기능 : 네트워크 필수 항목, 학습 결과 확인, 에러 로그 확인 등


    ○ 이미지 학습데이터 자동 편성(분류) 컴포넌트 제작(제작 이휘수/설계 성경욱) 

      - 목적 : 다중 이미지 분류 예측 결과를 활용해 Label별로 이미지 데이터의  

                 편성 작업을 자동화

                 --> 학습데이터 수작업 편성 작업을 최소화

      - 고려사항

         . 오분류(misclassification) 파일을 찾기 쉽게 한다. ( 파일이름 제일 뒤에 MSC를 기록한다)

          ☞ ZIP파일을 다운 받아 푼 후 파일탐색기에서 MSC로 Search하면 됨  

         . From Label, To Label을 파일에 표시한다. 어느 라벨에서 이동했는지를 알수 있게 한다.

          ex) Cat_To_Dog_기존파일명_MSC.jpg  

               <- Dog로 분류되어 Cat폴더에서 Dog폴더로 이동된 파임.

         .zip파일 생성 및 다운로드 기능 제공

      - 이미지 학습데이터 자동 생성 컴포넌트 초안 제작 : ~ TBD

      - 베타 버전 릴리즈 : ~ TBD


