Working on moving data into the code_reviews table for a final round of analysis before the school year comes to a close.

This week I generated a query to return the number of files in a code review that are fixed for a vulnerability in the next year.

```
sql
SELECT DISTINCT ON(cur_psf.filepath)
cur_cr.issue, cur_ps.composite_patch_set_id, cur_psf.filepath, vuln_cr.issue, vuln_cve.cvenum_id, vuln_cf.filepath 
FROM code_reviews AS cur_cr 
  INNER JOIN patch_sets AS cur_ps ON cur_cr.issue = cur_ps.code_review_id
  INNER JOIN patch_set_files AS cur_psf ON cur_ps.composite_patch_set_id = cur_psf.composite_patch_set_id
  INNER JOIN commit_filepaths AS vuln_cf ON cur_psf.filepath = vuln_cf.filepath
  INNER JOIN commits AS vuln_co ON vuln_cf.commit_hash = vuln_co.commit_hash
  INNER JOIN code_reviews AS vuln_cr ON vuln_co.commit_hash = vuln_cr.commit_hash
  INNER JOIN code_reviews_cvenums AS vuln_cve ON vuln_cr.issue = vuln_cve.code_review_id
WHERE cur_cr.issue = [some issue] AND vuln_cr.created > [cur_cr.created] AND vuln_cr.created <= [cur_cr.created + 1year];
```