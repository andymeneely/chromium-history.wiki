My primary goal this week is still verification. We have expanded the table to include:

* vuln_misses_1yr - description: the number of code reviews I participated in this period (~1yr) that had files that were involved in a vulnerability fix in the next year.
* vuln_misses_6yr - description: the number of code reviews I participated in this period (~1yr) that had files that were involved in a vulnerability fix in the next 6 months.
* vuln_fixes_owned - description: the number of code reviews I owned in this period (~1yr) that was for a vulnerability fix.
* vuln_fixes_owned - description: the number of code reviews I participated in this period (~1yr) that was for a vulnerability fix.
* perc_missed_vuln - description: the percentage of my participations in this period (~1yr) that included a file involved in a vulnerability fix in the next year.

I have verified to a certain extent the first four, but I haven't been able to verify the fifth. The queries have been tweaked so I have put the most recent versions here. The verification process is continuing, the table has been verified to about 80%, I'm working on completing this to 100%.

Give list of the code reviews fixing a cve. We then count the ownership for each row (cve review fix in the time period)
```sql
SELECT cvenum_id, issue, owner_id, created FROM code_reviews 
INNER JOIN code_reviews_cvenums ON code_reviews.issue = code_reviews_cvenums.code_review_id 
WHERE created >= '" + earlyBoundary + "' AND created < '" + lateBoundary + "' 
ORDER BY cvenum_id, issue desc;
```
Give a list of all participants on each code review fixing a cve. We then count the participations. 
```sql
SELECT cvenum_id, code_reviews.issue, code_reviews.owner_id, dev_id, created, review_date FROM code_reviews 
INNER JOIN code_reviews_cvenums ON code_reviews.issue = code_reviews_cvenums.code_review_id 
INNER JOIN participants ON participants.issue = code_reviews.issue
WHERE created >= '" + earlyBoundary + "' AND created < '" + lateBoundary + "' 
ORDER BY cvenum_id, issue desc;
```

This is essentially the same query but we got rid of a column that was included in distinct. It was causing us to count a vuln_miss multiple times unintentionally. 
```sql
SELECT DISTINCT ON(code_reviews_cvenums.cvenum_id, missed_code_reviews.issue, participants.dev_id)
      code_reviews_cvenums.cvenum_id,
      code_reviews.issue,
      fix_commits.created_at,
      missed_code_reviews.issue,
      missed_commits.created_at,
      participants.dev_id,
      missed_commit_filepaths.filepath
FROM code_reviews
     INNER JOIN code_reviews_cvenums ON code_reviews.issue = code_reviews_cvenums.code_review_id
     INNER JOIN commits AS fix_commits ON code_reviews.commit_hash = fix_commits.commit_hash
     INNER JOIN commit_filepaths AS fix_commit_filepaths ON fix_commits.commit_hash = fix_commit_filepaths.commit_hash
     INNER JOIN commit_filepaths AS missed_commit_filepaths ON missed_commit_filepaths.filepath = fix_commit_filepaths.filepath
     INNER JOIN commits AS missed_commits ON missed_commits.commit_hash = missed_commit_filepaths.commit_hash AND missed_commits.created_at > (fix_commits.created_at - interval '1 year') AND missed_commits.created_at < fix_commits.created_at
     INNER JOIN code_reviews AS missed_code_reviews ON missed_code_reviews.commit_hash = missed_commits.commit_hash
     INNER JOIN participants ON participants.issue = missed_code_reviews.issue
WHERE participants.dev_id = 1 AND missed_code_reviews.created >= '2008-09-01 00:00:00' AND missed_code_reviews.created < '2010-01-26 00:00:00' ORDER BY code_reviews_cvenums.cvenum_id, missed_code_reviews.issue, participants.dev_id;
```