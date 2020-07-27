Idea: remove all commits related to ktlint, create clean history only for diktat.

### Checklist:
* [ ] Create forks and archives of current repo
* [ ] Merge all pull requests
* [ ] Using `git fast-export` and `git filter-repo` clean history
  * [ ] Count LOC and commits to make sure everything looks reasonable
* [ ] Force push updated repo
* [ ] All developers should perform fresh clone