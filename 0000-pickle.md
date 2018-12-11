http://www.incodom.kr/%ED%8C%8C%EC%9D%B4%EC%8D%AC/%EB%AA%A8%EB%93%88/pickle

주의할 점! #
단, pickle 모듈을 사용할 때 주의할 점은 데이터를 저장, 불러올 때에 파일 형식을 바이트(b) 형식으로 읽고 써야 한다는 점이다.

file = open('text.txt','wb')
file = open('text.txt','rb')

1. Dictionary 
  >> import pickle
  >> favorite_color = { "lion": "yellow", "kitty": "red" }
  >> pickle.dump( favorite_color, open( "save.p", "wb" ) )
  >> favorite_color = pickle.load( open( "save.p", "rb" ) )


2. Class
  >> import pickle
  >> class test:
         var='data'
  >> a = test()
  >> save_file = open('test.pickle','wb')
  >> pickle.dump(a, save_file)
  >> save_file.close()
  >> read_file = open('test.pickle','rb')
  >> b = pickle.load(read_file)
  >> read_file.close()
  >> b.var
  'data'