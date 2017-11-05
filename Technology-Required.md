Here are links to documentation and tutorials that teach you about the various technologies used in ESLWriter.

## Soft skills required from you before joining us:
* **English thinking**, for example:
  * searching information with English queries on **Google**
  * distinguishing and reading **OFFICIAL documents** in English
  * finding solutions to technical problems on **Stack Overflow**
* formatting and styling messages with **[Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)** in Slack
* **proficient Python** programming
* **Linux shell**

We recommend using [Sublime Text 3](https://www.sublimetext.com/) as your main code editor. Several ways to make it more powerful for Django projects:
* Install [Package Control](https://packagecontrol.io/installation) in Sublime Text
* Find and install package `Djaneiro` in Package Control
* Other useful packages: `SublimeCodeIntel`, `BracketHighlighter`, `Color Highlighter`, `ConvertToUTF8`

## Programming Languages

[JavaScript](https://en.wikipedia.org/wiki/JavaScript)
* [Try JavaScript](https://www.javascript.com/)
* [Codecademy JavaScript Course](https://www.codecademy.com/learn/javascript)
* [MDN JavaScript](https://developer.mozilla.org/en-US/docs/Learn/JavaScript)
* [JavaScript Guide](http://www.htmldog.com/guides/javascript/)

[HTML](https://en.wikipedia.org/wiki/HTML)
* [Codecademy HTML and CSS Course](https://www.codecademy.com/learn/web)
* [MDN HTML](https://developer.mozilla.org/en-US/docs/Learn/HTML)
* [HTML Guide](http://www.htmldog.com/guides/html/)

[CSS](https://en.wikipedia.org/wiki/CSS)
* [MDN CSS](https://developer.mozilla.org/en-US/docs/Learn/CSS)
* [CSS Guide](http://www.htmldog.com/guides/css/)
* [Codrops CSS Reference](https://tympanus.net/codrops/css_reference/)
* [cssreference.io](http://cssreference.io/)

## Frameworks

[jQuery](https://en.wikipedia.org/wiki/JQuery)
* [Codecademy jQuery](https://www.codecademy.com/learn/jquery)
* [jQuery API](http://api.jquery.com/)

[Bootstrap 3](http://v3.bootcss.com/)
* [Basics](http://v3.bootcss.com/css/)
* [Components](http://v3.bootcss.com/components/)
* [Advanced Components](http://v3.bootcss.com/javascript/)

## Database

This is for if you are working on the backend.

* [MongoDB](https://docs.mongodb.com/manual/)
* [Robo 3T](https://robomongo.org/): MongoDB client with GUI
* [MongoDB Shell (mongo)](https://docs.mongodb.com/getting-started/shell/client/)
* [PyMongo](https://api.mongodb.com/python/current/): Python interface to MongoDB
* [SQLite3](https://www.sqlite.org/index.html): default database for models in Django

## Collaboration using Github and Git Bash
Our typical collaboration workflow (called [Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)):

0. 克隆远端代码到本地 `git clone ...`，切换到开发分支 `git checkout dev` ，基于开发分支创建自己的分支 `git branch <branch-name>`

1. **修改前** 用 `git branch` 和 `git pull` 命令，保证永远在正确的分支的最尖端基础上修改。（善用Github网站，多点点上面的各种按钮，比如点击右上角 **Fork按钮旁边的数字** 可以查看远端代码的分支和提交状态）

2. **提交前** 先 `git pull` ；如果有冲突pull失败，则运行 `git stash` `git pull` `git stash pop` 的组合，并解决冲突的文件

3. **查看修改**，用 `git status` 和 `git diff` ，整理规范代码，只 `git add` 确实要提交的文件

4. **提交修改** `git commit -m "Write an understandable summary"` ，完成一个完整功能会累积1或多次commit，本地提交不满意可以 `--amend` 追加或合并或删除等，直到整理成条理清晰的提交记录

5. **推送提交** 到远端 `git push` ；一旦push到远端即永久共享给所有人，无法反悔，所以 **保证每次push的应为能正常运行的版本**

6. **代码审核** ，Github网站的每次提交都有一个页面用来检查提交，可以逐行评论和讨论

注意事项：

0. **勿使用merge命令**，通常新的分支用于探索新改进，最终会**被merge到dev中去**并删除

1. 自己的分支通常不需要跟进dev的更新，除非dev发布了重要补丁，则应该在收到通知更新后，在自己的分支上用 `git rebase origin/dev` 命令重演分支后的提交和修改

2. 如果只想将别人的某一次提交而不是整条提交链应用在自己代码上，用 `git cherry pick ...`

3. 参考[Git教程](https://www.atlassian.com/git/tutorials/)