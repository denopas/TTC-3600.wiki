# Welcome to the TTC-3600 wiki!

The TTC-3600 data set is a collection of Turkish news and articles including categorized 3,600 documents from 6 well-known portals (Hürriyet, Posta, İha, HaberTürk, Radikal, and Zaman) in Turkey. The name of the portals are as follows:

* http://dosyalar.hurriyet.com.tr/rss.
* http://www.posta.com.tr/rss.
* http://www.iha.com.tr/rss.html.
* http://www.haberturk.com/rss.
* http://www.radikal.com.tr/rss/.
* http://www.zaman.com.tr/rss_rssMainPage.action?sectionId=341.


Documents of TTC-3600 dataset are collected between May-July 2015 via Rich Site Summary (RSS) feeds from 6 categories of the respective portals. TTC-3600 is created in order to perform text mining operations on Turkish and make experimental results re-producable. It has 4 different forms in terms of pre-processing: 

* Original: No pre-processing step is applied. 
* FPS-5: The first five characters of terms are selected as stem and stop-words elimination is performed. 
* FPS-7: The first seven characters of terms are selected as stem and stop-words elimination is performed. 
* Zemberek-Stemmed: Zemberek NLP toolkit is utilized for stemming and stop-words elimination is performed. 

Each form of TTC-3600 dataset includes two types of files.

* The first file with ".txt" extension contains the names and contents of the features
* The second file in ARFF (Attribute-Relation File Format) Weka format that describes a list of instances sharing a set of features.