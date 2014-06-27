[**Git Book**](http://git-scm.com/book) <br>
[**Git for Beginners: Definitive Practical Guide**](http://stackoverflow.com/questions/315911/git-for-beginners-the-definitive-practical-guide) <br>
[**Git Visual Cheatsheet**](http://www.ndpsoftware.com/git-cheatsheet.html)
***
[**Changing Commit Author:**](http://stackoverflow.com/questions/10946893/git-name-and-email-address-configuration)
```
git config —global user.name "Your Name"
git config —global user.email you@example.com
git commit —amend —reset-author
```
[**Fix Corrupt Git Index:**](http://makandracards.com/makandra/5899-how-to-fix-a-corrupt-git-index)
```
rm .git/index
git reset
```

[**Edit Incorrect Commit Message:**](http://stackoverflow.com/questions/179123/edit-an-incorrect-commit-message-in-git)
```
git commit --amend
```
***
Flowchart to get you out of a git mess...click to enlarge
[<img src=http://justinhileman.info/article/git-pretty/git-pretty.png>](http://justinhileman.info/article/git-pretty/git-pretty.png)