Welcome to the Sentiment_Analysis1 wiki!

***
**First attempt**
1) we have a text.csv for training.it contains 38932 reviews on hotel rooms.

2) split it in to training and validation set with 31180 for training and 7852 for validation

3) Now preprocess the text :1st_place_medal: : 
            
            remove the html tags , unnecessary spaces, -,#,%,"
            remove the stopwords
4) Then we built a word2vec matrix for the available words and replaced the unknown word with unknown tag.
5) Now it had 300 features for every word.so the dims for 1 sentence was (len(sentence),300).
6) now we average the word embeddings for every sentence and this will have a shape(training samples,300)
7) to this features we build a 2 dense layers and then we get a val acc of 0.85(tried tweaking the layers and the best acc was 0.86) and the training remained around 0.88.
  
***     
       
