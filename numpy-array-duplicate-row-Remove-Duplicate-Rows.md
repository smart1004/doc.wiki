https://blog.naver.com/jaychun01/221324783228   

https://stackoverflow.com/questions/31097247/remove-duplicate-rows-of-a-numpy-array

> new_array = [tuple(row) for row in data]   
> uniques = np.unique(new_array)   

----------------
https://blog.naver.com/curce/221089310423
1) numpy.concatenate  
배열들을 기존에 있던 축(axis) 방향으로 합친다
a = np.array([1,2,3,4])
b = np.array([10,20,30,40])
print np.concatenate((a,b), axis=0)
[ 1  2  3  4 10 20 30 40]

기존 a,b 배열은 1차원 배열이므로 두번째 축을 지정하면 에러가 발생한다  
print np.concatenate((a,b), axis=1)
IndexError: axis 1 out of bounds [0, 1)
[출처] numpy array 합치기|작성자 졸리면주무시던지