场景描述：管理者发现错误地合并merge一个pr到主分支，需要回退版本

*面向仓库管理者*

1. 将远程仓库origin同步到本地master

    `git pull origin master`

2. 查看当前分支的版本历史
    
    `git log`

3. 回退本地master版本

    `git reset --hard [commit]`

4. 强制远程库回退

    `git push -f`