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
11.  