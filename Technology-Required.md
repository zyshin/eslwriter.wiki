Here are links to documentation and tutorials that teach you about the various technologies used in ESLWriter.

## Soft skills required from you before joining us:
* **English thinking**, including:
  * searching information with English queries on **Google**
  * distinguishing and reading high-quality **OFFICIAL documents** in English
  * finding solutions to technical problems on **Stack Overflow**
* a sense of nice presentation to others, e.g., keeping good documentation, formatting and styling messages with **[Markdown](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)** in Slack
* **proficient Python** programming (more than [小白的Python新手教程](https://www.liaoxuefeng.com/wiki/001374738125095c955c1e6d8bb493182103fac9270762a000))
* **Linux shell** ([《鸟哥的Linux私房菜》](http://cn.linux.vbird.org/linux_basic/linux_basic.php))

## Coding Environment
We recommend using [Sublime Text 3](https://www.sublimetext.com/) as your main code editor, for both frontend and backend development. Several ways to make it more powerful for Django projects:
* Install [Package Control](https://packagecontrol.io/installation) in Sublime Text
* Find and install package `SublimeCodeIntel` and `Djaneiro` in Package Control
* Other useful packages: `BracketHighlighter`, `Color Highlighter`, `ConvertToUTF8`

### Code Style
It is important to keep in mind that your work is in collaboration with others. So, you should align with a standard code style.
* Python: [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html)
* HTML+CSS: [Code style for frontend](http://codeguide.co/) ([Chinese translation](http://codeguide.bootcss.com/))

## Programming Languages

要开发一个实际可用的B/S系统，需要能够熟练综合运用前端(HTML+CSS+JS)和后端(Python)等核心技术。以下推荐的学习材料由Web最底层开始向上不断封装，实际为了开发方便通常选取最高层的封装工具，但万变都不离底层的原理

HTML + CSS + jQuery基础:
* http://www.w3school.com.cn/index.html  (in Chinese)

[JavaScript](https://en.wikipedia.org/wiki/JavaScript)
* [Try JavaScript](https://www.javascript.com/)
* [Codecademy JavaScript Course](https://www.codecademy.com/learn/javascript)
* [MDN JavaScript](https://developer.mozilla.org/en-US/docs/Learn/JavaScript)
* [JavaScript Guide](http://www.htmldog.com/guides/javascript/)
* [小白的零基础JavaScript全栈教程](https://www.liaoxuefeng.com/wiki/001434446689867b27157e896e74d51a89c25cc8b43bdb3000) (in Chinese)
* [JavaScript秘密花园](http://bonsaiden.github.io/JavaScript-Garden/zh/) (早年写js踩过各种坑，读完豁然开朗)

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
* http://learn.jquery.com/  (in Chinese)
* http://www.jquery123.com/  (in Chinese)

[Bootstrap 3](https://getbootstrap.com/docs/3.3/) ([Chinese translated mirror site](http://v3.bootcss.com/))
* [Basics](http://v3.bootcss.com/css/)
* [Components](http://v3.bootcss.com/components/)
* [Advanced Components](http://v3.bootcss.com/javascript/)
* [Helper classes list](https://bootstrapcreative.com/resources/bootstrap-3-css-classes-index/)
* [Layout builder](http://www.ibootstrap.cn/)
* [Make a website](https://www.codecademy.com/learn/make-a-website)

[Django](https://docs.djangoproject.com/en/1.11/)
* [Official tutorial](https://docs.djangoproject.com/en/1.11/intro/tutorial01/)
* [The Django book](https://djangobook.com/the-django-book/) ([Chinese translation](http://djangobook.py3k.cn/2.0/))

## Database

This is for if you are working on the backend.

* [MongoDB](https://docs.mongodb.com/manual/)
* [Robo 3T](https://robomongo.org/): MongoDB client with GUI
* [MongoDB Shell (mongo)](https://docs.mongodb.com/getting-started/shell/client/)
* [PyMongo](https://api.mongodb.com/python/current/): Python interface to MongoDB
* [SQLite3](https://www.sqlite.org/index.html): default SQL database for models in Django

## Collaboration using Github and Git Bash
Our typical collaboration workflow (called [Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)):

0. 克隆远端代码到本地 `git clone ...`，切换到开发分支 `git checkout dev` ，基于开发分支创建自己的分支 `git branch <branch-name>`
1. **修改前** 每次用 `git branch` 、 `git checkout` 和 `git pull` 命令，保证永远在正确的分支的最尖端基础上修改。（善用Github网站，多点点上面的各种按钮，比如点击右上角 **Fork按钮旁边的数字** 可以查看远端代码的分支和提交状态）

    1.1. 如果本地彻底改乱了，则用 `git reset --hard origin/<branch>` 命令强行重置成远端的版本，或者直接 `git branch -d <branch>` 删除本地分支重新checkout和pull

2. **提交前** 每次先 `git pull` ；如果有冲突pull失败，则运行 `git stash` `git pull` `git stash pop` 的组合，并解决冲突的文件
3. **查看修改**，每次用 `git status` 和 `git diff` ，整理规范代码，只 `git add` 确实要提交的文件
4. **提交修改** `git commit -m "Write an understandable summary"` ，完成一个完整功能会累积1或多次commit，本地提交不满意可以 `--amend` 追加或合并或删除等，直到整理成条理清晰的提交记录
5. **推送提交** 到远端 `git push` ；一旦push到远端即永久共享给所有人，无法反悔，所以 **保证每次push的应为能正常运行的版本**
6. **代码审核** ，Github网站的每次提交都有一个页面用来检查提交，可以逐行评论和讨论

注意事项：

0. `git pull` 通常不加参数，特别是如果pull的分支名称不匹配会自动执行merge，应避免
1. 自己的分支通常不需要跟进dev的更新，除非dev发布了重要补丁，则应该在收到通知更新后，在自己的分支上用 `git rebase origin/dev` 命令重演提交，删除远端Github上的旧分支后再push ([为什么不推荐用merge？](https://www.atlassian.com/git/tutorials/merging-vs-rebasing))
2. 如果只想将别人的某一次提交而不是整条提交链应用在自己代码上，用 `git cherry pick ...`
3. 参考[Git教程](https://www.atlassian.com/git/tutorials/)