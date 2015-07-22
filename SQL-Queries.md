To list the number of versions from one Article

`SELECT count(article_id) as sum, title, article_id`
`FROM version`
`Group BY title `
`ORDER BY sum desc`