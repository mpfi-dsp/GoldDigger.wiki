This page describes how the parts of the web tool work together conceptually.


The main files involved in the structure of the webtool are views.py, models.py, urls.py, and HTML files within a templates folder. Views The flow of information through the webtool works as follows:
1. The user requests a URL by clicking on a link or typing into the search bar of a browser.
2. Django checks if the URL exists and is valid. 
3. The URL links to a view in views.py 
