##  如何更新代码？

1. 需要你的电脑安装 [Git for Windows](https://gitforwindows.org/)，安装按照默认选项即可。

2. CLion 中，点击菜单栏的「VSC」-「Git」-「Git Clone...」，URL 栏填入`https://github.com/youngsamwei/DongmenDB.git`，并指定好目录，就会下载一份带版本控制的代码。

3. 以后每次需要更新代码，点击菜单栏的「VSC」-「Update Project...」或快捷键「Ctrl + T」或导航栏上的按钮，即可弹出更新代码的界面，使用默认的方式即可。新代码与你的代码有冲突的话会给你提示。

![faq-update-project](https://github.com/youngsamwei/DongmenDB/blob/master/doc/image/faq-update-project.png?raw=true)

如果你想用 git 组织自己的代码，以便为代码保存修改历史以及提交 bug，可以参考[这个教程](http://www.bootcss.com/p/git-guide/)。

## 如何运行测试？

导航栏上运行按钮左边有一个下拉菜单，里面能够选择要编译的目标，其中就包含了各种测试。

![faq-run-test.png](https://github.com/youngsamwei/DongmenDB/blob/master/doc/image/faq-run-test.png?raw=true)

你也可以在做实验的过程中根据需要点击「Edit Configuration...」里自己配置新的测试，从而分步实验功能。
