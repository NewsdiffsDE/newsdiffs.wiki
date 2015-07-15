To list the number of versions from one Article

SELECT COUNT(  `article_id` ) AS sum, title
FROM  `version` 
GROUP BY title