
## commit metadata
### Timestamps
author and committer timestamps 
- wildly invalid offset
- committer timestamp before author timestamp


Examples of corruption this repository demonstrates
- invalid timezone values in committer and author dates
- invalid timestamps in general ()


https://github.com/frrouting/frr i believe has a commit with an invalid timestamp

### Authorship
author and committer names/emails:
- full name and email stored in email field
- full name and email stored in name field
- multiple @ signs in committer email (example: augur)
- multiple @ signs in author email (example: augur

## Size

### By commit count

linux kernel
maybe something from android???? LOL
https://github.com/jshchnz/codemaxxed

https://www.youtube.com/watch?v=a4BxvWs9PGE

## By bytes per commit
huge repo by lots of bytes

https://github.com/apache/airflow-site-archive - only 151 total commits, but a lot of them look like this: 
https://github.com/apache/airflow-site-archive/commit/c1655a99cdcb97ea2493191befea3d83c5baeb50
"sync S3 to github" LOL

https://github.com/backstage/upgrade-helper-diff - only 432 commits but with 
https://github.com/backstage/upgrade-helper-diff/commit/b55913faed826dad73db2a8aee9ada1076e54035


## Branching

branch that isnt based on the same tree as the repo (git merge allow unrelated histories, aka two root commits)

"criss-cross merges" https://git-scm.com/docs/git-merge-base

    
## Meta
Other places to look to find examples of jank

the perceval repo has some tests cases of things thhey have found during the years: https://github.com/chaoss/grimoirelab-perceval/blob/main/tests/test_git.py.
The data directory has some testing repos to reproduce some of these cases: https://github.com/chaoss/grimoirelab-perceval/tree/main/tests/data/git 