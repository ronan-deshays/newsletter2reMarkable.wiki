# How given flow works

*Please note that PAD programmation is self explanatory. The main process is here quickly described, but you can import code in PAD for further informations.*

1. Instantiate Edge and Outlook in [Main](flow_and_subflows/Main.txt) flow
2. Launch every subflow (one for each type of newsletter, see [Supported newsletter types](https://github.com/ronan-deshays/newsletter2reMarkable#supported-newsletter-types) section) one after another, currently only [LeMonde](flow_and_subflows/LeMonde.txt) subflow is provided.

*For each newsletter subflow* :

3. Get emails based on criteria to customize depending on the needs of the end user and structure of newsletter. E.g. for LeMonde : 
   - get a link which enables to view newsletter in browser, in subflow [LeMonde](flow_and_subflows/LeMonde.txt)
   - iteratively collect every link which refers to an article, in subflow [html_url2articles_url](flow_and_subflows/html_url2articles_url.txt)
4. Send every article collected to remarkable by opening the article's link and clicking the read on remarkable extension button [article_url2reMarkable](flow_and_subflows/article_url2reMarkable.txt)

# Currently supported newsletter types

💡  See "Future of this project" to know which types will be supported next. Do not hesitate to contribute, if you added another type of newsletter support.

## Newspapers

[LeMonde](https://www.lemonde.fr/) is a french newspaper. A paid subscription to this newspaper gives access to premium articles and weekly and daily newsletter, which contains a few links to articles sorted by themes.

## How to add support for another newsletter type

⚠️ Please follow *Getting started page / How to use section* steps before following the steps below.

In your PAD project :
1. Create a new subflow with a name of your choice
2. Call this subflow in the Main flow
3. Adapt the ```regexp_article_url``` variable to your needs
4. Adapt the "View it in a web browser" parameter (e.g., for LeMonde, it is "Voir dans un navigateur"...) to your needs. It tells to PAD how to recognize the url which will be used to collect every article links.