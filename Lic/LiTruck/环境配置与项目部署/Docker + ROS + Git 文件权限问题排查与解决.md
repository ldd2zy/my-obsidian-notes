## 1. 问题背景

在 Ubuntu 宿主机和 Docker 容器中共同开发 ROS 项目时，经常会遇到 Git 文件权限问题。

典型报错：

```
unable to unlink old 'build/.built_by': Permission denied
unable to unlink old 'build/CATKIN_IGNORE': Permission denied
unable to unlink old 'build/CMakeCache.txt': Permission denied
unable to unlink old 'build/CMakeFiles/3.16.3/CMakeCCompiler.cmake': Permission denied
```

也可能出现：

```
Permission denied
Operation not permitted
cannot create directory
unable to unlink old
```

这些问题通常不是 Git 本身故障，而是 Linux 文件所有权和访问权限不一致造成的。

## 2. 问题根本原因

### 2.1 Docker 与宿主机共享项目目录

当前项目路径：

宿主机：

```
/home/ldd/mult_truck-main
```

Docker 容器：

```
/home/ldd/mult_truck-main
```

Docker 通过 bind mount 将宿主机项目目录映射到容器内部。

```
Ubuntu 宿主机
/home/ldd/mult_truck-main
          |
          | Docker bind mount
          |
          v
Docker 容器 ros1
/home/ldd/mult_truck-main
```

这意味着：

**容器内部对共享目录的文件操作，实际上会直接影响宿主机上的文件。**

### 2.2 root 与普通用户交替操作

假设：

- Ubuntu 宿主机使用用户 `ldd`。
    
- Docker 容器默认使用用户 `root`。
    
- CLion Toolchain 使用 UID 1000、GID 1000。
    

如果 Docker 使用 root 编译：

```
docker exec -it ros1 bash
```

然后执行：

```
catkin_make
```

新生成的文件可能属于：

```
root root
```

宿主机查看：

```
ls -l build/CMakeCache.txt
```

可能得到：

```
-rw-r--r-- 1 root root ... CMakeCache.txt
```

此时宿主机用户 `ldd` 执行：

```
git checkout
git pull
```

Git 需要删除或覆盖这些文件，但普通用户没有相应权限，于是报错：

```
Permission denied
```

### 2.3 为什么 Git 会报 unable to unlink old？

Git 在更新文件时，可能需要：

1. 删除旧文件。
    
2. 创建新文件。
    
3. 写入更新后的内容。
    

Linux 中，删除文件通常需要对其所在目录拥有写入和执行权限。

如果目录属于 root，普通用户没有相应权限，就可能无法删除旧文件。

因此：

```
unable to unlink old
```

本质上通常是文件或父目录权限不足。

---

## 3. 第一步：检查当前用户和文件所有权

所有检查和修复命令，优先在 Ubuntu 宿主机终端执行。

进入项目：

```
cd /home/ldd/mult_truck-main
```

查看当前用户：

```
whoami
id
```

查看 UID 和 GID：

```
id -u
id -g
```

当前开发用户 `ldd` 对应的 UID/GID 通常是：

```
1000:1000
```

注意：实际 UID/GID 应以 `id` 命令输出为准。

### 检查 build 和 devel 目录

```
ls -ld build devel
```

检查目录中是否存在 root 所有的文件：

```
find build devel -user root -ls | head -30
```

如果看到：

```
root root ... build/CMakeCache.txt
root root ... devel/...
```

说明存在 root 创建的文件。

### 检查其他目录

如果 build 和 devel 没有问题，可以进一步检查：

```
find src -user root -ls | head -30
```

如果怀疑 Git 仓库本身的权限有问题：

```
ls -ld .git
find .git -user root -ls | head -20
```

不要一开始就修改整个项目，先定位具体目录。

---

## 4. 第二步：修复文件所有权

### 4.1 修复 build 目录

在宿主机执行：

```
cd /home/ldd/mult_truck-main

sudo chown -R ldd:ldd build
```

### 4.2 修复 devel 目录

```
sudo chown -R ldd:ldd devel
```

### 4.3 如果 src 目录也存在 root 文件

先检查：

```
find src -user root -ls | head -30
```

确认存在问题后，再修复对应目录：

```
sudo chown -R ldd:ldd src
```

注意：只有确认目录存在 root 权限污染时才执行，不要无条件修改整个项目。

### 4.4 chown 命令解释

```
sudo chown -R ldd:ldd build
```

参数含义：

|参数|含义|
|---|---|
|sudo|使用管理员权限|
|chown|修改文件所有者|
|-R|递归处理目录及其子目录|
|ldd|新的文件所有者|
|ldd|新的所属用户组|
|build|需要修改的目录|

### 4.5 修复后检查

```
ls -ld build devel

find build devel -user root -ls | head -20
```

正常情况下，build 和 devel 应属于：

```
ldd ldd
```

如果没有输出 root 文件，说明这两个目录中已经没有 root 所有的文件。

最后：

```
git status
```

重新执行之前失败的 Git 操作。

---

## 5. 第三步：从源头避免 root 创建文件

只修复文件权限是不够的。

如果以后 Docker 仍然使用 root 编译、启动 ROS 节点，就可能再次产生相同问题。

因此需要统一 Docker 的运行用户。

### 5.1 查看 ros1 容器默认用户

宿主机执行：

```
docker inspect ros1 --format '{{.Config.User}}'
```

如果没有输出，通常表示容器使用默认 root 用户。

### 5.2 查看 ldd 的 UID/GID

宿主机执行：

```
id ldd
```

如果输出：

```
uid=1000(ldd) gid=1000(ldd)
```

那么 Docker 中可以使用：

```
-u 1000:1000
```

### 5.3 docker exec 指定普通用户

原来的命令：

```
docker exec -it ros1 bash
```

默认可能以 root 进入容器。

修改为：

```
docker exec -u 1000:1000 \
  -e HOME=/home/ldd \
  -it ros1 bash
```

这样进入容器后，执行：

```
whoami
id
echo $HOME
```

预期：

```
ldd
uid=1000(ldd) gid=1000(ldd)
/home/ldd
```

### 5.4 Docker 内启动 ROS 节点

原来的启动方式：

```
docker exec -it \
  -w /home/ldd/mult_truck-main \
  ros1 \
  /bin/bash -c 'source devel/setup.bash; roslaunch multtruck_pkg demo.launch'
```

建议修改为：

```
docker exec -u 1000:1000 \
  -e HOME=/home/ldd \
  -it \
  -w /home/ldd/mult_truck-main \
  ros1 \
  /bin/bash -c 'source devel/setup.bash; roslaunch multtruck_pkg demo.launch'
```

这样 ROS 节点就会以普通用户身份运行。

其他 launch 启动命令也采用相同方式。

注意：如果某个 ROS 节点确实需要特殊系统权限，应单独处理，不要因此让整个项目都使用 root。

---

## 6. 第四步：CLion Docker Toolchain 用户配置

之前 CLion 使用 Docker Toolchain 时，也需要注意用户身份。

建议在 Docker Toolchain 的 Additional run options 中配置：

```
-u 1000:1000 \
--network host \
-e HOME=/home/ldd \
-e LD_LIBRARY_PATH=/opt/ros/noetic/lib \
-e ROS_MASTER_URI=http://127.0.0.1:11311 \
-e ROS_HOSTNAME=127.0.0.1
```

参数说明：

|参数|作用|
|---|---|
|-u 1000:1000|使用普通用户 UID/GID|
|--network host|与宿主机共享网络|
|HOME|指定用户主目录|
|LD_LIBRARY_PATH|指定 ROS 动态库路径|
|ROS_MASTER_URI|指定 ROS Master 地址|
|ROS_HOSTNAME|指定 ROS 通信主机名|

注意：

- `HOME` 应与实际用户主目录一致。
    
- UID/GID 应与宿主机项目所有者一致。
    
- 环境变量要分别使用 `-e` 设置。
    
- 不要将多个环境变量错误地拼接成一个变量。
    

---

## 7. 第五步：start_all.sh 统一修改

原来的启动命令：

```
docker exec -it -w /home/ldd/mult_truck-main ros1 ...
```

建议统一为：

```
docker exec -u 1000:1000 \
  -e HOME=/home/ldd \
  -it \
  -w /home/ldd/mult_truck-main \
  ros1 ...
```

例如：

```
gnome-terminal -- bash -c "\
docker exec -u 1000:1000 -e HOME=/home/ldd \
-it -w /home/ldd/mult_truck-main ros1 \
/bin/bash -c 'source devel/setup.bash; roslaunch multtruck_pkg demo.launch'; exec bash"
```

其他几个 launch 终端同样修改：

```
demo.launch
sim_decision.launch
hybrid_a_star_multi.launch
v2n_only.launch
```

这样可以让多车 ROS 仿真系统统一使用普通用户运行。

---

## 8. 以后遇到 Git 权限问题的标准处理流程

建议按照以下顺序排查。

### 第一步：确认当前用户

```
whoami
id
```

### 第二步：检查项目目录所有权

```
cd /home/ldd/mult_truck-main

ls -ld build devel src .git
```

### 第三步：查找 root 创建的文件

```
find build devel -user root -ls | head -30
```

必要时检查：

```
find src .git -user root -ls | head -30
```

### 第四步：修复对应目录

例如：

```
sudo chown -R ldd:ldd build devel
```

如果其他目录也存在问题，针对性修复。

### 第五步：检查 Git

```
git status
```

### 第六步：重新执行 Git 操作

例如：

```
git pull
git checkout <分支名>
git merge <分支名>
```

### 第七步：检查 Docker 启动用户

```
docker exec ros1 id
```

如果发现 ROS 节点仍然以 root 运行，就检查对应的 `docker exec` 命令是否缺少：

```
-u 1000:1000 -e HOME=/home/ldd
```

---

## 9. 一键检查与修复脚本

可以在项目根目录创建：

```
fix_permissions.sh
```

脚本内容：

```
#!/bin/bash

# Docker + ROS 项目权限检查与修复
# 在 Ubuntu 宿主机执行

PROJECT="/home/ldd/mult_truck-main"
OWNER="ldd:ldd"

cd "$PROJECT" || exit 1

echo "========== 1. 当前用户 =========="

whoami
id

echo
echo "========== 2. 检查目录 =========="

ls -ld build devel src .git

echo
echo "========== 3. 检查 root 文件 =========="

for dir in build devel src .git; do
    if [ -d "$dir" ]; then
        echo "检查目录：$dir"
        find "$dir" -user root -ls 2>/dev/null | head -20
    fi
done

echo
echo "========== 4. 修复 build/devel =========="

for dir in build devel; do
    if [ -d "$dir" ]; then
        sudo chown -R "$OWNER" "$dir"
    fi
done

echo
echo "========== 5. 再次检查 =========="

for dir in build devel; do
    if [ -d "$dir" ]; then
        find "$dir" -user root -ls 2>/dev/null | head -20
    fi
done

echo
echo "========== 6. Git 状态 =========="

git status

echo
echo "检查与修复完成"
```

赋予执行权限：

```
chmod +x fix_permissions.sh
```

执行：

```
./fix_permissions.sh
```

注意：此脚本默认只修复 build 和 devel，不会自动修改 src 和 .git。若检查发现它们也有 root 文件，应先确认原因，再单独修复。

---

## 10. 不推荐的处理方式

### 不要使用 sudo 执行 Git

不推荐：

```
sudo git pull
sudo git checkout
sudo git reset
```

原因：Git 可能以 root 身份创建或更新仓库文件，导致后续普通用户再次遇到权限问题。

### 不要使用 chmod -R 777

不推荐：

```
chmod -R 777 .
```

原因：

- 所有用户都获得读写执行权限。
    
- 破坏正常的文件权限管理。
    
- 不能真正解决 root 与普通用户之间的所有权问题。
    

### 不要无条件 chown 整个系统目录

不推荐：

```
sudo chown -R ldd:ldd /
```

也不建议不检查就对整个系统或所有 Docker 挂载目录进行递归修改。

应当只修复项目中确认存在问题的目录。

---

## 11. 最终总结

### 核心原因

```
Docker 容器 root 用户
        |
        | 在共享目录中创建文件
        v
宿主机项目文件属于 root
        |
        | 宿主机 ldd 用户执行 Git
        v
Git 无法删除或覆盖文件
        |
        v
Permission denied
```

### 最佳实践

|开发环节|统一规则|
|---|---|
|Ubuntu 宿主机 Git|使用 ldd|
|Ubuntu 宿主机编译|使用 ldd|
|Docker ROS 节点|使用 UID 1000/GID 1000|
|Docker 内编译|使用 UID 1000/GID 1000|
|CLion Docker Toolchain|使用 `-u 1000:1000`|
|文件权限修复|使用 `sudo chown`|

**最重要的一句话：**

Docker 与宿主机共享项目目录时，尽量保证两边使用相同的 UID/GID 操作文件。

以后遇到 Git 的 `Permission denied`，优先检查文件所有权，不要第一时间使用 sudo 执行 Git。