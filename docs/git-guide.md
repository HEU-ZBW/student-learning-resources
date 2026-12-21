# Git入门教程

## 1. Git简介

Git是一种分布式版本控制系统，主要用于管理文件的修改记录，
支持多人协作开发、分支管理以及历史版本追踪。

## 2. Git与GitHub的区别

- Git：用于版本控制的工具。
- GitHub：基于Git的代码托管与协作平台。

## 3. Git常用命令

| 命令 | 功能 |
|---|---|
| git init | 初始化本地仓库 |
| git clone | 克隆远程仓库 |
| git status | 查看工作区状态 |
| git add | 将修改添加到暂存区 |
| git commit | 创建提交记录 |
| git push | 将本地提交推送到远程仓库 |
| git pull | 获取并整合远程仓库的更新 |
| git log | 查看历史提交记录 |

## 4. Git基本提交流程

在已配置远程仓库的本地项目中执行：

```bash
git status
git add .
git commit -m "Update project documentation"
git push
```

## 5. Git分支管理

分支允许开发者独立完成不同任务，
避免直接影响主分支。

```bash
git branch
git switch -c dev
git switch main
```

上述命令分别用于查看分支、创建并切换分支、
切换到已存在的main分支。

## 6. Pull Request

Pull Request简称PR，是开发者向目标分支
提出合并修改的请求。

基本协作流程：

1. 创建个人开发分支。
2. 在个人分支完成修改。
3. 提交修改。
4. 创建Pull Request。
5. 由其他成员审核。
6. 将修改合并到主分支。

## 7. 学习资源

Git官方网站：https://git-scm.com/

GitHub官方文档：https://docs.github.com/
