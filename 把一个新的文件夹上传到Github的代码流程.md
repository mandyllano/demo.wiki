1. $git init   
git init命令把现目录变成git可以管理的仓库，会发现目录下多了一个.git 文件（本地仓库）
2. $git add demo.html  
git add告诉git，文件添加到了本地的仓库。
3. $git commit -m “wrote a demo web ” 
git commit告诉git，文件提交到了本地的仓库。其中，-m后面输入的是本次提交的说明。  
注意，git add可以反复连续使用多次，添加多个文件。然后最后使用一次git commit。  
4. $git remote add origin +仓库的SSH Key   
远程库的名字就是origin,这步就是把一个已有的本地仓库与远程库关联。  
5. $git push -u origin master:master(本地分支：远程分支)  
第一次推送master分之的所有内容；此后，每次本地提交，使用git push origin master推送最新修改  
6. $git clone +仓库的SSH Key  
把远程库克隆到本地。  
7. $git pull origin master:mater（远程分支：本地分支）     
 
