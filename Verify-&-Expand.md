The last week I have been working on verifying and expanding our inquiry into "missed vulnerabilities". Since we are defining this concept from scratch, I am working on coming up with several implementations of the query that tell us slightly different things. By defining "missed vulnerabilities" in a variety of ways and comparing them, we will be able to trust the metric further. 

It is challenging because the queries we are writing for this metric are very complex, and mistakes are easily made. Dr. Meneely and I are also verifying that each query we write is giving us the information we intend. 

We have added a direct count for "fixed vulnerabilities" where we are counting how many vulnerabilities a developer has owned a code review that fixed a vulnerability. Since we are now going for metrics of 'blaming' developers in a sense, it is logical to give them credit for the fixes they are involved in as well.

```sql 
SELECT cvenum_id, issue, owner_id, created, commits.commit_hash, author_id, created_at 
    FROM code_reviews 
    INNER JOIN code_reviews_cvenums ON code_reviews.issue = code_reviews_cvenums.code_review_id 
    INNER JOIN commits ON commits.commit_hash = code_reviews.commit_hash    
    WHERE created >= '" + earlyBoundary + "' AND created < '" + lateBoundary + "' 
    ORDER BY cvenum_id, issue desc ```