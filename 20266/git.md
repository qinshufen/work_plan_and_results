git diff
看尚未暂存的文件更新了哪些部分
git diff --staged  git diff --cached 查看已经暂存起来的变化
git commit -m "commit message"
git commit -a -m 'added new benchmarks'  把所有已经跟踪过的文件暂存起来一并提交

#从 Git 中移除某个文件，就必须要从已跟踪文件清单中移除 取消暂存
删除之前未修改，也没有存放到暂存区 用 git rm 文件名字
删除之前修改过并且已经放到暂存区域的话，则必须要用强制删除选项 -f 
git rm -f
文件保留在磁盘，但是并不想让 Git 继续跟踪
git rm --cached README
git rm 用glob模式
$ git rm log/\*.log log/目录下扩展名为.log文件 


重命名
git mv file1 file2


提交历史
git log
一个常用的选项是 -p，用来显示每次提交的内容差异。 你也可以加上 -2 来仅显示最近两次提交：
到每次提交的简略的统计信息，你可以使用 --stat 选项： git log --stat
git log --文件路径    关心某些文件或者目录的历史提交
git log --pretty=oneline
撤销操作
提交完了才发现漏掉了几个文件没有添加，或者提交信息写错了
git commit --amend
这个命令会将暂存区中的文件提交。 如果自上次提交以来你还未做任何修改，那么快照会保持不变，而你所修改的只是提交信息。

取消暂存文件
git reset HEAD 文件名

取消修改
git checkout -- [file] 是一个危险的命令，这很重要。 你对那个文
件做的任何修改都会消失 你只是拷贝了另一个文件来覆盖它。 除非你确实清楚不想要那个文件了，否则不要使用这个命令。
如果你仍然想保留对那个文件做出的修改，但是现在仍然需要撤消，我们将会在 Git 分支 介绍保存进度与分支；
这些通常是更好的做法。

远程仓库
git remote  会列出你指定的每一个远程服务器的简写。
git remote -v 示需要读写远程仓库使用的 Git 保存的简写与其对应的 URL
添加远程仓库
git remote add <shortname> <url> 
example： git remote add pb https://github.com/paulboone/ticgit

git fetch [remote-name]
git fetch pb  拉取 Paul 的仓库中有但你没有的信息 不会合并到当前工作分支上

如果你使用 clone 命令克隆了一个仓库，命令会自动将其添加为远程仓库并默认以 “origin” 为简写。 所
以，git fetch origin 会抓取克隆（或上一次抓取）后新推送的所有工作。 必须注意 git fetch 命令会将
数据拉取到你的本地仓库 - 它并不会自动合并或修改你当前的工作。 当准备好时你必须手动将其合并入你的工
作。
如果你有一个分支设置为跟踪一个远程分支（阅读下一节与 Git 分支 了解更多信息），可以使用 git pull 命
令来自动的抓取然后合并远程分支到当前分支。 这对你来说可能是一个更简单或更舒服的工作流程；默认情况
下，git clone 命令会自动设置本地 master 分支跟踪克隆的远程仓库的 master 分支（或不管是什么名字的默
认分支）。 运行 git pull 通常会从最初克隆的服务器上抓取数据并自动尝试合并到当前所在的分支

推送到远程仓库
git push [remote-name] [branchname]
git push origin master  一般是main

查看远程仓库的信息
git remote show origin

远程仓库重命名
git remote rename pb paul

移除远程仓库
git remote rm paul

打标签
列出标签 git tag
一个轻量标签很像一个不会改变的分支 - 它只是一个特定提交的引用。
然而，附注标签是存储在 Git 数据库中的一个完整对象。 它们是可以被校验的；其中包含打标签者的名字、电子
邮件地址、日期时间；还有一个标签信息；并且可以使用 GNU Privacy Guard （GPG）签名与验证。 通常建议
创建附注标签，这样你可以拥有以上所有信息；但是如果你只是想用一个临时的标签，或者因为某些原因不想要
保存那些信息，轻量标签也是可用的。

创建附注标签 tag 命令时指定 -a 选项：
git tag -a v1.4 -m 'my version 1.4' -m 选项指定了一条将会存储在标签中的信息
轻量标签
git tag v1.4-lw

git tag <标签名> <提交的哈希值>
git tag -a v1.2 9fceb02
默认情况下，git push 命令并不会传送标签到远程仓库服务器上。 在创建完标签后你必须显式地推送标签到
共享服务器上。 这个过程就像共享远程分支一样 - 你可以运行 git push origin [tagname]。
如果想要一次性推送很多标签，也可以使用带有 --tags 选项的 git push 命令。 这将会把所有不在远程仓库
服务器上的标签全部传送到那里。
git push origin --tags

别名
Git 并不会在你输入部分命令时自动推断出你想要的命令。 如果不想每次都输入完整的 Git 命令，可以通过 git
config 文件来轻松地为每一个命令设置一个别名。
 git config --global alias.co checkout
$ git config --global alias.br branch
$ git config --global alias.ci commit
$ git config --global alias.st status
输入 git commit 时，只需要输入 git ci
git config --global alias.last 'log -1 HEAD'

Git分支
创建分支
git branch testing
切换分支
git checkout testing

分支切换会改变你工作目录中的文件
在切换分支时，一定要注意你工作目录里的文件会被改变。 如果是切换到一个较旧的分支，你
的工作目录会恢复到该分支最后一次提交时的样子。 如果 Git 不能干净利落地完成这个任务，
它将禁止切换分支。

要新建一个分支并同时切换到那个分支上
git checkout -b iss53  添加一个-b参数

git merge 要被合并的分支名字上
git branch -d hotfix 删除分分支

有时候合并操作不会如此顺利。 如果你在两个不同的分支中，对同一个文件的同一个部分进行了不同的修
改，Git 就没法干净的合并它们。 如果你对 #53 问题的修改和有关 hotfix 的修改都涉及到同一个文件的同一
处，在合并它们的时候就会产生合并冲突：你可以在合并冲突后的任意时刻使用 git status 命令来查看那些因包含合并冲突而处于未合并
（unmerged）状态的文件：
git branch 列出分支表

git branch --merged
git branch --no-merged

最佳工作流
许多使用 Git 的开发者都喜欢使用这种方式来工作，比如只在 master 分支上保留完全稳定的代码——有可能仅
仅是已经发布或即将发布的代码。 他们还有一些名为 develop 或者 next 的平行分支，被用来做后续开发或者
测试稳定性——这些分支不必保持绝对稳定，但是一旦达到稳定状态，它们就可以被合并入 master 分支了。 这
样，在确保这些已完成的特性分支（短期分支，比如之前的 iss53 分支）能够通过所有测试，并且不会引入更
多 bug 之后，就可以合并入主干分支中，等待下一次的发布。
你可以用这种方法维护不同层次的稳定性。 一些大型项目还有一个 proposed（建议） 或 pu: proposed
updates（建议更新）分支，它可能因包含一些不成熟的内容而不能进入 next 或者 master 分支。 这么做的
目的是使你的分支具有不同级别的稳定性；当它们具有一定程度的稳定性后，再把它们合并入具有更高级别稳定
性的分支中。 再次强调一下，使用多个长期分支的方法并非必要，但是这么做通常很有帮助，尤其是当你在一
个非常庞大或者复杂的项目中工作时。

发送分支
如果希望和别人一起在名为 serverfix 的分支上工作，你可以像推送第一个分支那样推送它。 运行 git push (remote) (branch):
git push origin serverfix
跟踪远程分支
git push -u origin serverfix
git checkout -b serverfix origin/serverfix

跟踪分支是与远程分支有直接关系的本地分支。
git checkout -b [branch] [remotename]/[branch]
git checkout --track origin/serverfix 这个会在本地创建与远程仓库origin 同名的分支   本地已有该分支时候，不可以解决该问题
git checkout -b sf origin/serverfix  本地分支与远程分支有不同的名字
git clone 自动创建一个跟踪origin/master分支
由于 git pull 的魔法经常令人困惑所以通常单独显式地使用 fetch 与 merge 命令会更好一些。

删除远程分支
git push origin --delete serverfix

整合分支最容易的方法是 merge 命令。 它会把两个分支的最新快照（C3 和 C4）以及二者最近的
共同祖先（C2）进行三方合并，合并的结果是生成一个新的快照（并提交）。
你可以提取在 C4 中引入的补丁和修改，然后在 C3 的基础上应用一次。 在 Git 中，这种
操作就叫做 变基。 你可以使用 rebase 命令将提交到某一分支上的所有修改都移至另一分支上，就好像“重新
播放”一样。
git checkout experiment 切换到experiment
git rebase master
把experiment 的特性嫁接到master master的指针没有改变，需要进行一次合并
在进行一次合并
git checkout master
git merge experiment
变基操作的目标基底分支 master   与merge相反的  不过结果一样

你创建了一个特性分支server，为服务端添加了一些功能，提交了 C3 和 C4。 然后从 C3 上创建了特性分支 client，为客户端添加
了一些功能，提交了 C8 和 C9。 最后，你回到 server 分支，又提交了 C10。
假设你希望将 client 中的修改合并到主分支并发布，但暂时并不想合并 server 中的修改，因为它们还需要经
过更全面的测试。 这时，你就可以使用 git rebase 命令的 --onto 选项，选中在 client 分支里但不在
server 分支里的修改（即 C8 和 C9），将它们在 master 分支上重放：
git rebase --onto master server client  可以直接在master分支中运行此命令
快速合并
git checkout master
git merge client
git rebase [basebranch] [topicbranch]
可以直接将特性分支（即本例中的 server）变基到目标分支（即 master）上
git rebase master server
git checkout master
git merge server
git merge [basebranch] [topicbranch] 容易发生章鱼合并
merge指令最好切换到basebranch 在进行合并

warning：如果一个分支已经推送到远程仓库（如 GitHub、GitLab），或者已经被其他人拉取（clone/fetch）到他们自己的仓库中，就不要对这个分支执行 rebase。

Git 项目包含四个长期分支：master、next，用于新工作的 pu（proposed updates）和用于维护性向后移植
工作（maintenance backports）的 maint 分支。

项目工作流程
1. 项目维护者推送到主仓库。
2. 贡献者克隆此仓库，做出修改。
3. 贡献者将数据推送到自己的公开仓库。
4. 贡献者给维护者发送邮件，请求拉取自己的更新。
5. 维护者在自己本地的仓库中，将贡献者的仓库加为远程仓库并合并修改。
6. 维护者将合并后的修改推送到主仓库。
github上的流程
1. 从 master 分支中创建一个新分支
2. 提交一些修改来改进项目
3. 将这个分支推送到 GitHub 上
4. 创建一个合并请求
5. 讨论，根据实际情况继续修改
6. 项目的拥有者合并或关闭你的合并请求

修改最后一次提交的信息
git commit --amend
修改多个提交信息
git rebase -i HEAD~3 最近3次提交
不要涉及任何已经推送到中央服务器的提交

多合并分支，解决小冲突
git merge --abort 
紧急取消当前正在进行但尚未完成的合并操作，并把你仓库里的所有文件恢复到执行 git merge 之前的状态。

git rerere
允许你让 Git 记住解决一个块冲突的方法，这样在下一次看到相同冲突时，Git 可以为你自动地解决它
启用 rerere功能
git config --global rerere.enabled true




















































