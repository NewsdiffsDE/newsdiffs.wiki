You want to write a parser for a News Site. 
Congratulations. All you need to know, is written down here.


### These should be filled in by self._parse(html)
    self.date = article creation date
    self.title = article headline
    self.byline = author of this spezific article
    self.body = article itsself without ads oder site-links
    self.real_article = If set to False, ignore this article

### Currently unused, but useful
    self.meta = []

### append suffix, like '?fullpage=yes' or '?print=true', to urls for the full-article view
    SUFFIX = ''      

### List of domains this should parse   
    domains = [] 

### Used when finding articles to parse
    feeder_pat   =  Look for links matching this regular expression
    feeder_pages = [on these pages]


### Now, here is a sample parser. Feel free to modify it for your personal one.

    from baseparser import BaseParser
    from BeautifulSoup import BeautifulSoup

    class myNewParser(BaseParser):
        SUFFIX = '?fullpage=yes'
        domains = ['www.news-site.de']

        feeder_pat   = '^http://www.news-site.de/(topic1|topic2|topic3)/[a-z]'
        feeder_pages = ['http://www.news-site.de/topic1/index.html',
                        'http://www.news-site.de/topic2/index.html'
                        'http://www.news-site.de/topic3/index.html']

        def _parse(self, html):
            soup = BeautifulSoup(html, convertEntities=BeautifulSoup.HTML_ENTITIES,
                                 fromEncoding='utf-8')

            self.meta = soup.findAll('meta')

            #article headline
            elt = soup.find('h2', {'class': 'article-title'})
            if elt is None:
                self.real_article = False
                return
            self.title = elt.getText()
 
            # byline / author
            author = soup.find('span', {'class': 'header_author'})
            self.byline = author.getText() if author else ''

            # article date
            created_at = soup.find('span', 'articlemeta-datetime')
            self.date = created_at.getText() if created_at else ''

            #article content
            div = soup.find('div', 'article-body')

            # if there is no article-text, it is no article. Continue with the next one
            if div is None:
                self.real_article = False
                return     
   
            # find and modify this function in BaseParser
            div = self.remove_non_content(div)     

            # removes additional content which we don't want to use 
            map(lambda x: x.extract(), div.findAll('div', {'class':'ad'})) 

            # concatenates all paraphrases to one text  
            self.body = '\n' + '\n\n'.join([x.getText() for x in div.childGenerator()
                                            if isinstance(x, Tag) and x.name == 'p'])
