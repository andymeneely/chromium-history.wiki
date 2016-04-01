My primary goal this week is still verification. We have expanded the table to include:

* vuln_misses_1yr - description: the number of code reviews I participated in this period (~1yr) that had files that were involved in a vulnerability fix in the next year.
* vuln_misses_6yr - description: the number of code reviews I participated in this period (~1yr) that had files that were involved in a vulnerability fix in the next 6 months.
* vuln_fixes_owned - description: the number of code reviews I owned in this period (~1yr) that was for a vulnerability fix.
* vuln_fixes_owned - description: the number of code reviews I participated in this period (~1yr) that was for a vulnerability fix.
* perc_missed_vuln - description: the percentage of my participations in this period (~1yr) that included a file involved in a vulnerability fix in the next year.

I have verified the first four. 
```
sql
SELECT cvenum_id, issue, owner_id, created FROM code_reviews 
INNER JOIN code_reviews_cvenums ON code_reviews.issue = code_reviews_cvenums.code_review_id 
WHERE created >= '" + earlyBoundary + "' AND created < '" + lateBoundary + "' 
ORDER BY cvenum_id, issue desc
```
