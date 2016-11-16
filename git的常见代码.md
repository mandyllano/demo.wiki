1. $git status：可以显示仓库当前的状态  
2. $git diff：如果git status告诉说有文件被修改过，git diff可以查看修改的内容。git diff HEAD -- demo.html 
3. $git log：可以查看提交历史。$git log --pretty=oneline 显示一行输出信息  
4. HEAD指针指向当前版本。上一个版本HEAD^,上上个版本HEAD^^，往上100个版本HEAD~100。  
5. **$git reset --hard commit_id：回退到以前的版本**  (链接考过版本回退，可以再说说用git log找到版本号)
6. $git reflog:可以查看每一次命令和相应的版本号。找到历史命令，以便确定要回到哪个版本。        
7. 除了手动撤销修改，也可以使用git命令来撤销修改。$git checkout -- file：把file文件在工作区的修改全部撤销。如果该文件自修改之后还没有被放到暂存区，那么就撤销到和版本库一样的状态。如果该文件已经添加到暂存区，又作了修改，现在撤销修改就回到添加到暂存区后的状态。   
8. 在git add到暂存区之后，想撤销，使用$git reset HEAD demo.html：可以把暂存区的修改撤销掉，重新放回工作区。git reset命令既可以回退版本，也可以把暂存区的修改回退到工作区。HEAD表示最新的版本。然后再使用git checkout -- demo.html再丢弃工作区的修改。  
9. rm demo.html：删除demo.html文件。  
10. $git rm demo.html:从版本库中删除demo.html文件。 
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
22. 
 