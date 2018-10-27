
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.pipeline import Pipeline

tfidf = TfidfVectorizer(tokenizer=tokenizer, ngram_range=(2,2), min_df=2, stop_words = stops, 
                        max_features = 20000, lowercase = True, sublinear_tf=True, use_idf=True)

### tfidf_matrix 얘네들은 저장해두고 불러와 사용할수 없는가? 
미리 전처리를 해두지 않으면 만드는데 시간이 많이 걸릴 것 같다