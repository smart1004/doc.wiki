3개의 클래스에 대해 설명을 하고 있다
http://nate9389.tistory.com/1138    


class specific recall   
https://www.researchgate.net/figure/Population-cumulative-confusion-matrix-showing-classification-accuracy-for-the-best_fig4_228812391


한글 좋다
http://bcho.tistory.com/1206   


분류 결과표 Confusion Matrix   
https://datascienceschool.net/view-notebook/731e0d2ef52c41c686ba53dcaf346f32/   

http://scikit-learn.org/stable/auto_examples/model_selection/plot_confusion_matrix.html#sphx-glr-auto-examples-model-selection-plot-confusion-matrix-py   


https://www.quora.com/How-can-I-create-a-confusion-matrix-in-MS-Excel   
Use =COUNTIFS.
Example
Predictions in column B and truths in column C.
Create a 3x3 table in E1:G3. Truth positive value in E2, truth negative in E3. Prediction positive in F1 and prediction negative in G1.
Top-left cell of the matrix (cell F2) would be =COUNTIFS ($B:$B,1,$C:$C,1) where 1 represents positive in a data point that is a true-positive. You maybe have TRUE or “Yes” or something else so change 1 to that on your formula. Bottom-left, =COUNTIFS ($B:$B,1,$C:$C,0). And I'll let you work out the rest!
