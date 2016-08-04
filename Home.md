Welcome to the Topic-Modeling-lda2vec wiki!

Includes:

-> iPython notebooks for topic modeling using lda2vec for identifying hidden relations between S&P companies using their wiki pages

-> d3 force directed graph implementation to visualize relationships between news articles from Google News

-> NER task on articles using MITIE and feature hashing to obtain unique topic vectors. Tried agglomerative clustering and Kmeans from scikit learn, better than random scores but worse than the topic vectors obtained form lda2vec. NER vectors lack semantic understanding of text and basically only rely on the occurrence of tokens across difference articles. 

-> NER is an efficient way to filter articles according to portfolio/entity, will add in the visualization stage.

-> Web development using JADE, Icanhazjs, Mustache coupled together, to show visualization of news articles clustered into topics as well as portfolios.

-> Named Entity Recognition of the CONLL dataset using bidirectional Gated Recurrent Units/ plain RNNs