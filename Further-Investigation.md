My attention has been diverted into a more critical investigating approach. I seek to find the correlations between how developers are identified by their centrality other than from betweenness and closeness. From the developer_snapshots table, I have been analyzing the columns: degree and own_ct (ownership count). These two .....

`SELECT COUNT(c.commit_hash), COUNT(cf.filepath) 
    FROM commits c 
    INNER JOIN commit_filepaths cf 
    ON (c.commit_hash=cf.commit_hash) 
    WHERE author_id = [dev_id];
`