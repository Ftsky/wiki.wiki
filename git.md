# 修改GIT仓库URL
## 1. 到项目所在目录找到git地址的配置文件，在文件内更改git的URL
## 2. 直接使用git命令修改git地址
    git remote set-url origin URL   // 更换远程仓库地址，URL为新地址。
## 3. 删除现有仓库地址，重新添加
    git remote rm origin  // 删除现有远程仓库

    git remote add origin url   // 添加新远程仓库