# Linux基础命令

## 1. Linux简介

Linux是一个开源操作系统内核，基于Linux内核构建的
操作系统发行版广泛应用于服务器、嵌入式系统、
云计算和软件开发等领域。

## 2. 文件与目录管理命令

| 命令 | 功能 | 示例 |
|---|---|---|
| pwd | 查看当前工作目录 | pwd |
| ls | 查看目录中的文件 | ls -l |
| cd | 切换工作目录 | cd test |
| mkdir | 创建目录 | mkdir test |
| touch | 创建空文件或更新时间戳 | touch hello.txt |
| cp | 复制文件 | cp a.txt b.txt |
| mv | 移动或重命名文件 | mv a.txt b.txt |
| rm | 删除文件 | rm a.txt |

## 3. 文件内容查看命令

| 命令 | 功能 |
|---|---|
| cat | 查看文件内容 |
| head | 查看文件开头部分 |
| tail | 查看文件末尾部分 |
| less | 分页查看文件内容 |

## 4. 系统信息查看命令

| 命令 | 功能 |
|---|---|
| whoami | 查看当前用户名 |
| uname | 查看系统信息 |
| ps | 查看进程信息 |
| top | 动态查看系统运行状态 |
| df -h | 查看磁盘空间使用情况 |
| free -h | 查看内存使用情况 |

## 5. 基本操作示例

```bash
pwd
ls
mkdir test
cd test
touch hello.txt
ls
```

以上命令依次完成查看当前目录、创建目录、
进入目录以及创建文件等操作。

## 6. 注意事项

使用rm命令删除文件时应仔细确认文件路径，
避免误删除重要文件。

## 7. 学习资源

Linux内核官方网站：https://www.kernel.org/
