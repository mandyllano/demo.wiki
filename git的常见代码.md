1. $git status：可以显示仓库当前的状态  
2. $git diff：如果git status告诉说有文件被修改过，git diff可以查看修改的内容。git diff HEAD -- demo.html.  git diff不加参数直接输入此命令比较的是工作目录(Working tree)和暂存区域快照(index)之间的差异,也就是修改之后还没有暂存起来的变化内容。   
3. $git log：可以查看提交历史。$git log --pretty=oneline 显示一行输出信息  
4. HEAD指针指向当前版本。上一个版本HEAD^,上上个版本HEAD^^，往上100个版本HEAD~100。  
5. **$git reset --hard commit_id：回退到以前的版本**  (链接考过版本回退，可以再说说用git log找到版本号)（http://www.cnblogs.com/zhongxinWang/p/4205339.html 这个链接不错）  
6. $git reflog:可以查看每一次命令和相应的版本号。找到历史命令，以便确定要回到哪个版本。        
7. 除了手动撤销修改，也可以使用git命令来撤销修改。$git checkout -- file：把file文件在工作区的修改全部撤销。如果该文件自修改之后还没有被放到暂存区，那么就撤销到和版本库一样的状态。如果该文件已经添加到暂存区，又作了修改，现在撤销修改就回到添加到暂存区后的状态。   
8. 在git add到暂存区之后，想撤销，使用$git reset HEAD demo.html：可以把暂存区的修改撤销掉，重新放回工作区。git reset命令既可以回退版本，也可以把暂存区的修改回退到工作区。HEAD表示最新的版本。然后再使用git checkout -- demo.html再丢弃工作区的修改。  
9. rm demo.html：删除demo.html文件。  
10. $git rm demo.html:从版本库中删除demo.html文件。git remove -r 文件夹:删掉本地仓库**暂存区**里的文件夹。删除掉文件夹后，要commit才能删除本地仓库中的文件夹。
11. $git branch dev:创建一个名字为dev的分支  
12. $git checkout dev:切换到dev分支上。以上两条代码可以合并，$git checkout -b dev:表示创建并切换分支  
13. $git branch:查看当前分支。（当前分支前会标有一个*号）  
14. $git merge dev:把dev分支的工作成果合并到master（当前分支）上。   
15. $git branch -d dev:删除dev分支。  
16. $git log --graph:查看分支合并图 （$git log --graph --pretty=oneline --abbrev-commmit） 
17. 先add再commit到分支上，merge合并分支时，如果出现冲突，则需要手动修改冲突，解决冲突后，再直接add和commit。  
18. 强制禁用Fast forward模式，采用--no--ff方式的git merge,就会在merge时生成一个新的commit，这样就可以在分支历史上看出分支的信息。  
$git merge --no--ff -m "merge with no--ff" dev（因为创建了新的commit，所以需要-m参数，来把commit描述写进去）。这样用git log可以查看到分支历史  
19. $git stash:当手头工作没有完成时，先把工作现场git stash一下，然后去修复bug，修复后，再git stash pop，回到工作现场。其中$git stash list可以查看工作现场。$git stash apply也可以恢复工作现场，但是回复后，stash内容并不删除，所以需要git stash drop来删除。而git stash pop恢复的同时，把stash的内容也删除了。也可以多次stash，恢复的时候，先用git stash list查看，然后恢复指定的stash，用命令$git stash apply stash@{0}。    
20. 如果要丢弃一个没有被合并过的分支，使用$git branch -d <name>会报错，要通过$git branch -D <name>强行删除。  
21. $git remote:查看远程库的信息。远程仓库的默认名称是origin。$git remote -v可以显示更详细的信息。  
22. $git checkout -b branch-name origin/branch-name:在本地创建和远程分支对应的分支。本地和远程分支的名称最好一致。  
当从远程库clone时，默认情况下，克隆后只能看到本地的master分支（用git branch查看）。要想创建远程origin的dev分支到本地，就用$git checkout -b dev origin/dev这个命令创建了本地dev分支。注意：我的理解是，怎么远程库origin会有dev分支，应该是因为使用$git push origin dev:dev把本地的dev分支推送到了远程库origin的dev分支上，所以就在远程库origin上有了dev分支）。**本地新建的分支如果不推送到远程，对其他人就是不可见的。**  
23. 当合作伙伴的最新推送和我试图推送的有冲突，就需要解决冲突。先直接使用$git pull抓取远程的新提交来试图合并，如果合并失败，说明要在本地文件内解决冲突，并在本地提交，即用git add和git commit提交，然后再使用git push origin branch-name就能成功。注意，如果直接$git pull后提示“no tracking information”则说明本地分支和远程分支的链接关系没有创建，用命令$git branch --set-upstream branch-name origin/branch-name。（我认为，当git pull的时候，可以使用$git pull origin 远程分支名:本地分支名 来代替直接使用$git pull，这样可以避免再调用$git branch --set-upstream再建立本地分支和远程分支的联系）。  
24. $git tag v1.0：打了一个新标签。可以使用$git tag查看所有标签。默认标签是打在最新提交的commit上的。  
25. 如果打算在以往的提交版本中打标签，那么先用$git log（$git log --pretty=oneline --abbrev-commit）找到历史提交的commit ID，再使用$git tag v1.0 6223947打上标签。  
26. $git show <tagname>：查看标签信息。  
27. $git tag -a v1.0 -m "version 1.0 released" 3628164,其中，-a指定标签名，-m指定说明文字。这样就创建了带有说明的标签。  
28. $git tag -d v1.0：删除标签。  
29. $git push origin <tagname>:把某个标签推送到远程。也可以一次性推送全部尚未推送到远程的本地标签，即使用$git push origin --tags  
30. 如果标签已经推送到远程，要删除远程标签就麻烦一些。先从本地删除：$git tag -d v1.0,然后从远程删除。删除命令是push，$git push origin :refs/tags/<tagname>
31. 在本地目录下关联远程仓库：git remote add origin +SSH Key 
取消本地目录下关联的远程仓库：git remote remove origin  
32. $git add --all:添加所有的文件夹里面的文件到本地仓库   
33. $git show:显示最后一次commit修改的内容，具体的代码改动情况。    
34. $git(回车):会得到一系列的关于git的常用指令和解释。  
35. $git fetch：详见http://www.csdn.net/article/2014-06-17/2820265-git    git fetch通常用来查看其他人的进程，因为它取回的代码对你本地的开发代码没有影响。git fetch origin master：取回origin主机的master分支。所取回的更新在本地主机上要用“远程主机名/分支名”的形式读取。比如，origin主机的master，就要用origin/master读取。git merge origin/master：在本地分支上合并origin/master   
35. git pull = git fetch +merge to local  

 