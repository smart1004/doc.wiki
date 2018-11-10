from sklearn.metrics import mean_squared_error, r2_score
ret.loc[0] = ['train', mean_squared_error(y_train, y_train_)
                      , r2_score(y_train, y_train_)]