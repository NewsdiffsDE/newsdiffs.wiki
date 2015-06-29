# write to database
scraper.py -> def update_article(article)


# form
get method à la `<form method="get" action="{% url 'article_history' %}">` -> verweist auf urls.py: `url(r'^article-history/(?P<urlarg>.*)$', 'frontend.views.article_history', name='article_history')`

# news_site
now: search for article.url and strip to domain
in future: field unter article