
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.pipeline import Pipeline

tfidf = TfidfVectorizer(tokenizer=tokenizer, ngram_range=(2,2), min_df=2, stop_words = stops, 
                        max_features = 20000, lowercase = True, sublinear_tf=True, use_idf=True)

