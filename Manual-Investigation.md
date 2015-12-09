The past two weeks I have been doing a lot of manual research on how sheriff hours correlate to centrality of a developer. I first started out by looking for developers that were very central but had no sheriff hours. To be central, a developer must have a very high closeness and betweenness rate. To find this information, I pulled up data from one of our queries:

`SELECT * FROM developer_snapshots ORDER BY closeness desc;`

and

`SELECT * FROM developer_snapshots ORDER BY betweenness desc;`

From this query, I was able to locate a few developers with high closeness and low sheriff hours. Specifically, dev_id = 15 stood out very much so because they are very active in contributing to code and code reviews, however, do not have sheriff hours-- therefore being central and non-sheriff. This developer is also unique because they became a sheriff after being a straight developer for a few years. 

On the other side of things, I did more manual research on developers who were sheriffs but were not very central--did not contribute much to code, etc. Through this investigation, I did find a few developers that were interestingly not central but contained many sheriff hours. I have concluded that these two things are not always correlated since a sheriff could work many hours and not have any contribution to code and code reviews. This may be more behind the scenes explanations where sheriffs are performing more work on the code, or communicating to the developer directly to fix vulnerabilities rather than fixing it themselves. 

Looking into a few of the corresponding issues where these two cases arisen, there was also no correlation in the type of issue (i.e. department, feature, project area) from Chromium.

I anticipate on continuing my manual research and possibly writing new queries to see why some developers are more active than others based on the reasons/consequences.