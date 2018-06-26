In many institutions and hospitals, the medical reports are stored in html format, which makes them easy to parse. If the reports are sructured into sections, it becomes easy to select the sections that will be most informative for inference tasks.


## Text Parser
`text_parser` is the core script for parsing the html documents, it relies on the excellent [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/bs4/doc/), broadly used for web scraping. It performs the following actions:
* normalize the text in the soup
* removes useless tags
* fetch the text of the different sections
* returns for each document a dictionnary where keys are section names and values are sections content.

## Reports Parser
All this is wrapped up in `parser.ReportsParser` object for convenience. This transformer is compatible with scikit-learn [Pipeline API](http://scikit-learn.org/stable/modules/pipeline.html#pipeline) so it is easy to combine it wit other transformers. 

Note that you can gridsearch the hyperparameters of `ReportsParser`, to find for instance, the best sections of the reports, using sklearn's [GridSearch](http://scikit-learn.org/stable/modules/grid_search.html#grid-search)

A sample of a typical html report is given [here](https://github.com/DITEP/processing-toolbox/blob/master/data/report_example.html), to help understand the format and also for testing purpose.

However, some reports might not be as structured as this one, and therefore can not be parsed with BeautifulSoup. In that case, set the parameter `headers` to `None` in `ReportsParser` so that the transformer fetches all the text in the document.



