**A) DESCRIPTION ABOUT THE ICP**
This ICP entails performing TF-IDF and word2Vec tasks on 5 seperate text files containing data from blogs,news articles or any resource.
I will start of by performing Term-Frequency and Inverse Document Frequency on my documents which i will create. The Top10 TF-IDF words from these textfiles will then be found using basewords of the abstracts, lemmatized words and the ngram of these words. Lastly i will find the word2vector of top10 TF-IDF words found
**B)OBJECTIVE**
The objective of this ICP is to familiarize oneself with information Retrieval tasks as Term Frequency, Document Frequecy and word2Vec where i will first create 5 seperate text files containing data from news articles found online. Using these text files, our aim is to calculate TF-IDF and display the top10 words. moreso, i will lemmatize our words as well as apply ngram and find qureeqthe top10 TF-IDF words. this will aid us in comparing. Lastly, i will be reading my data to find words with higher cosine similarity for the top10 TF-IDF words

**C)DESIGN AND IMPLEMENTATION**
_**- Installing pyspark, importing all libraries needed for my task and creating 5 seperate text files and uploading into google colab**_
I created 5 text files and uploaded them into my google colab which made it easier for me to read
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/importing%20textfiles.png)
- _**Finding the top 10 TF-IDF words from our text files**_
i apply tokenization on my text to get the tokens
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/tokenization.png)
Calculating the top TF-IDF words for my input above
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/top10.png)
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/ngrams%20top10.1.png)

_**- Applying Lemmatization and then Finding the top10 TF-IDF words from our text files**_
for this task, i read my text files using spark and created a dataframe where i later obtained the lemmas for the words using wordnet lematizer and nltk library/ Then i was able to compute and found the TFIDF
**SCREENSHOTS FOR ABOVE EXPLANATION**
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/top10%20lemma.png)
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/lemmatization.png)
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/lemmatization2.png)
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/lemmatization%20final.png)
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/lemmatization%203.png)

showing the top 10 TF-IDF words for the lemmatized results
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/lemmatization%203.1.png)
_**Finding the top10 TF-IDF for the ngram based output**_
I applied ngram on my text and calculated the TF and IDF 
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/ngrams%20top10.png)
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/ngrams%20top10.1.png)
**2) Write a simple spark program to read a dataset and find the W2V similar words (words with higher cosine similarity) for the Top10 TF-IDF Words**
**a.Try without NLP**
Here, i will find the W2V for the top 10 TF-IDF without using NLP by importing my textfile, importing my libraries and then calculating the TF-IDF
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/w2v%20without%20NLP.png)
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/w2v%20without%20NLP%20result.png)
**b.Try with Lemmatization**
Here i will find the W2V for the top 10 TF-IDF after applying lemmatization
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/try%20with%20lemmatization.png)
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/try%20with%20lemmatization2.png)
**c.Try with NGrams**
Here, i will find the w2v for the top 10 TF-IDF after applying ngram on the text
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/try%20with%20ngrams.png)
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/try%20with%20ngrams2.png)
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/try%20with%20ngrams%20result.png}
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/try%20with%20ngrams%20result2.png)
COSINE SIMILARITY
From the screenshots below, you can see the words with higher cosine similarity and their synonyms as well as similarity score
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/cosine%20similarity.png)
![](https://github.com/clairendo4/KDM_ICP5/blob/main/SCREENSHOTS/cosine%20similarity%202.png)
**D)VIDEO LINK**
![](https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=ff3509df-64d9-4327-9e99-acd701887419)
**E)CONCLUSION**
After finding the TF-IDF top 10 words based on the criteria cited above, i noticed that there isn't much difference in the words as well as when i was calculating the word2vec or words with higher cosine similarity.
  **  i) WHAT I LEARNED IN THIS ICP**
I learned how TF which stands for Term Frequency and IDF which stands for Inverse Document Frequency, The term frequency count is compared to an inverse document frequency count and this ICP helped me learn how to calculate the TF-IDF of a text. Moreso, i learned how to find the words with higher cosine similarity in a text with NLP, without NLP, applying Lemmatization and using ngrams
   ** ii) CHALLENGES FACED IN THIS ICP**
i faced challenges at the level of understanding what was required in part 2 of the ICP, but after more research and studying i figured it out
