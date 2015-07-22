To list the number of versions from one Article

`SELECT count(article_id) as sum, title, article_id FROM version`
`group by title `
`order by sum desc`