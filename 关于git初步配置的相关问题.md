###git的三个配置文件  
1. /etc/gitconfig文件：系统中对所有用户都普遍适用的配置。若使用git config时用 --system选项，读写的就是这个文件。    
2. ~/.gitconfig文件：用户目录下的配置文件只适用于该用户。若使用git config时用 --global选项，读写的就是这个文件。  
3. .git/config文件：当前项目的Git目录中的配置文件，这里的配置仅仅针对当前项目有效。
每一个级别的配置都会覆盖上层的相同配置吗，所以.git/config里的配置会覆盖/etc/gitconfig中的同名变量。一般配置的是后两项的配置文件，即第二项和第三项的配置文件。
      
### 查看配置信息    
使用$git config --list  
有时候会看到重复的变量名，那就说明它们来自不同的配置文件，不过最终Git实际采用的是最后一个。 
一般登录Windows系统上，Git会找寻**用户**主目录下的.gitconfig文件。  

### 用户信息配置  
配置个人的用户名称和电子邮件。每次git提交时都会引用这两条信息，说明是谁提交了更新。  
使用$ git config --global user.name "zhaomengdi"  
   $ git config --global user.email "346455901@qq.com"  
如果用了--global选项，那么更改的配置文件就是位于用户主目录下的那个，以后所有的项目都会默认使用这里配置的用户信息。  
如果要在某个特定的项目中使用其他名字或者邮件，只要去掉--global选项重新配置一遍即可，新的设定保存在当前项目的.git/config文件里。 
   