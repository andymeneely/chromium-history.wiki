This week was a rather busy research week for all of us. Samantha and I created a [new issue](https://github.com/andymeneely/chromium-history/issues/247) last week and have working on given tasks for that issue. We started by adding new code metrics vuln_missed and vuln_misses that we can run against our other metrics per developer. I created a file `cr_analysis_results.rb` to run new correlations on these metrics along with the metrics that Sam pulled and joined from our `developer_snapshots` table to our `code_reviews` table.

After we ran our correlations on `vuln_misses` here are our results:

![image](https://cloud.githubusercontent.com/assets/9410071/15021550/7a717834-11f5-11e6-99b4-3f1ec3a61484.png)

