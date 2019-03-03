# March 2019: Alpha release

The alpha release of the impresso interface contains all the important features you expect from a newspaper interface: Search, search facets and a viewer which lets you read and explore newspaper articles. We are also rolling out some more advanced features: Named entities, topic models and collections.

Beware however that this is our very first release and that things can **still a bit rough around the edges**. Interface features, corpus, topic models and named entities are all still incomplete and have not yet reached their final shape, quality will improve significantly until the next release.

_Have you noticed something wrong or irritating in the interface? Let us know! You can use the **feedback icon** in the lower right of the interface, **email us directly at [info@impresso-project.ch](mailto:info@impresso-project.ch)** or contact us via our **[Slack channel](https://join.slack.com/t/impresso-community/shared_invite/enQtNTQ5MzEzNTk3MTY5LWM5NDMxOTFiOWM2OTAzY2ZjYmM2MjQ2``YzU5OTkwN2Y0NWRmNDRjY2UxMzcyYTVmOWRjN2RiMGM3OWQ2NmZmMjQ)**. We list some known issues below._



## What to expect from this release

### Corpus

For this first release we focused on adding **Swiss newspapers** to the corpus. Check the _Newspaper Titles_ segment in the interface to get an overview of what has been included in this release. This release shows the original uncorrected text material received from the archives.

### Search

Start your query with the search box by typing a first keyword and press enter. To add more keywords, repeat and press enter. Your keywords will appear below the search bar. Click on them to choose whether you want to include them or exclude them from your query. You can also choose between “exact”, “regular” and “fuzzy” precision in your search.

Change the scope of the query with the filters and validate the choice of the filters by clicking the “Search” button below.

You can limit date ranges in your search in two ways: 
* On the time boxes: you can navigate in the calendar or just type in the year you aim. Don’t forget to select a day to validate the chronological limits.
* On the timeline, the greyed area is the selected area, so change there the selection, go to the extremities of the timeline and when the mouse turns into a double arrow, move the grey area to the needed limits.

You can limit the scope of the query to one newspaper title. Selection of multiple newspapers as filters will be added at a later stage. Click on the title to select it. When selected it will appear below the search box, 

To expand again the scope to all newspaper titles, delete the selection by clicking on the cross in the box (??)

To start a new search, click on “Clear” at the bottom of the search panel to erase all filters you have set so far.


### Named entities mentions

Named entities are **automatically detected** names of **persons and locations**. Future releases will also include organisations. In the search bar you can already select whether you are interested e.g. in “Paris” as a person or a location. You may notice wrongly assigned entities - e.g. a location miscategorized as a person - quality will improve over time. Also note that for now entities are recognized and categorized (pers/org), but not yet disambiguated, i.e. attached to a unique referent. Consequently, the detected names “Bismarck”, “Otto von Bismarck” and “Bismark” (with an OCR mistake or typo) correspond to three different mentions, not yet linked all together. We explained named entity recognition a bit further here: _[ Named entity processing in a nutshell](https://impresso-project.ch/news/2018/06/12/tradingzone-ner.html)_.



### Topic models

Put very simply, topic models allow us to automatically identify articles which have words in common and may therefore be related to each other. Topic models can help you to get an overview of the different contexts in which for example “Europe” is mentioned in the corpus. You can also use topic models as filters to narrow down search results. In the “Topics” section you can filter all topics for keywords of interest and use the graph to explore visually how they overlap. Click on a topic to explore the underlying articles. We explain a bit more here: _[ About Topic Modeling on historical newspapers](https://impresso-project.ch/news/2018/09/07/tradingzone-tm.html)_.



### Collections

Collections let you **store and organize articles**. You are now able to add articles to your own collections. To add one article to one or more collection, use “add to collection” and here, define the name of the collection by typing it and clicking on “create new”. If you have already created one or several collections, you can add the article to the collection by clicking on them. When an article has been added to a collection, the labels of these collections will appear on the article listing.
To add several articles : on the side of the article list, notice the boxes that can help you select several articles at once and add them to one or several collections. Click on you username in the top right corner to get an overview of your collections.


### Known issues
* OCR quality is still low: Post-OCR correction has not yet been implemented, what we see is the current state of affairs and pure output from OCR software
* English appears as a language option: caused by very poor OCR which mislead the language recognition
* Some articles have no text: under investigation
* Blue overlays are sometimes off: Coordinates for article and word boundaries need to be fixed
* The interface is tested with Firefox and Chrome, Safari may cause problems






# April 2019: Beta release  

**This release will see important additions to the corpus and to the advanced features. Also, it will be a smoother user experience since many of the rough edges from the alpha release will be gone.**



### Corpus

We will add the **Luxembourgish newspaper** collections to the corpus. Additional **metadata** will be added to allow better filtering.



### Named entities

Named entities will now be disambiguated, this means that you will now be able to distinguish between **Paris (France) vs. Paris (Texas)**. We will also add an **entity page** which will give you an overview of how frequently it appeared in the corpus and which other entities it was associated with.



### OCR quality assessment

We will add an estimate of the quality of the OCR per article which allows to identify search problems related to poor OCR.



### Collections

You will now able to save your queries.





# June 2019: Public release

**For the first public release we add many more advanced features: text reuse detection, search keyword suggestion and visual collection comparison. In addition, we will add more newspapers from Switzerland.**



### Corpus

We will add more newspapers/periodicals from Switzerland such as for example **Schweizerisches Wirtschaftsarchiv** and **Bundesblatt**.



### Search

We will add a **visual search** function based on an index of all images in the corpus. This will let you e.g. trace occurrences of a given photo within the corpus.

You will now receive **suggestions for your search queries** to improve your results. We will have a **help page** with additional information about the interface in place as well as more **recipes**: examples for advanced searches that you can easily adapt for your own purposes.



### Text reuse

You will be able to **search for recurrent text segments** throughout the corpus. This will allow you to trace how e.g. a press release has been altered and how it spread over time and across newspapers.



### Collections

We will add a tool for the **visual comparison of collections** which will help you to detect where two collections overlap and differ.


### Post-OCR corrections

Depending on the newspaper font style (Gothic/Antiqua), different techniques can lead to sometimes dramatic improvements in the quality of character recognition. This in turn will  improve the quality of our text processing and yield for example better keyword searches, named entity recognition and finally more legible text.



### Evaluation and confidence scores for named entity recognition

The models used to extract entities will be evaluated against a ground truth which will cover several newspapers and 20 time periods. This will tell us **how well entity recognition works**. We will attempt to add confidence scores for each extracted entity mention in the interface.



### Recommendations

A first **recommendation service** will be available which will suggest articles with similar content.






# October 2019

**This release will add tools which allow you to track semantic shifts of words over time by taking into account how their “text neighbors” change. Other than that this release will have additional recommendation features and focus on improvements based on your feedback.**


### Search

We will add a **visual search** function based on an index of all images in the corpus. This will let you e.g. trace occurrences of a given photo within the corpus. 




### Article type distinction

We will plan to automatically **identify visually distinctive content types**. This will allow you to search - for example - only for mastheads, weather reports, crosswords or stock exchange listings. 



### Collections and queries
 
You will be able to **tag articles** in your collections and use those tags to retrieve subsets of your articles across collections.




_After the October release we will begin working on custom visualisation case studies. Here we seek to support scholars with their projects by providing customized data visualisations which match their specific research interests._