The developer_snapshots table has now been generated and verified. Kayla wrote correlations for the data we have added there. The results will be analyzed with more detail by Kayla but the most important part of the investigation is that there is no correlations between the percentage of files that I missed a vulnerability in and any other metric. Now I am working on moving some of this valuable data into the code_reviews table. 

This week we set goals and a plan for the end of the semester. The final goals are centered around the code_reviews table. There are 4 new tasks.

A code review is "flagged_vulnerable" if: 
     one or more files in the CR is fixed for a vulnerability in a CR in the next 6 months. 

Task #1 - Flag Code Reviews as "Flagged Vulnerable" 
- [1, 0] boolean flagged value ("flagged_vulnerable")
- [1, *] count of files within that are fixed for a vulnerability in a CR in the next 6 months. ("num_flagged_vulnerable")

Task #2 - Run correlations on "flagged_vulnerable" and "num_flagged_vulnerable" against columns in Code Reviews table:
- non_participating_revs, total_reviews_with_owner, owner_familiarity_gap, total_sheriff_hours

Task #3 - Move data from developer_snapshots into code_reviews with the following considerations:
1. The developer_snapshots table represents a developer in the time period of one year. 
2. With proper integration with the code_reviews table, we can represent how this code review 'fits into' the developer's network. 
3. The code_reviews table will now have data relating to all participator's work in the last year. 

Task #4 - Run correlations on "flagged_vulnerable" and "num_flagged_vulnerable" against the new columns in Code Reviews table. (To be determined)