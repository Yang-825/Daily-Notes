路飞学城（武沛齐老师 Git 课程）指令汇总

完全按照**武沛齐老师课程顺序+讲课重点**整理，分为11个模块，涵盖课程全部核心指令，可直接用于背诵、复习，重点内容标粗突出。

## 一、Git 初始配置（第一次安装必做）

武沛齐老师第一课必讲，全局配置用户名和邮箱，关联个人身份

```bash
# 全局配置用户名（建议与GitHub用户名一致）
git config --global user.name "你的用户名"

# 全局配置邮箱（建议与GitHub绑定邮箱一致）
git config --global user.email "你的邮箱@xxx.com"

# 查看所有全局/本地配置
git config --list

# 单独查看用户名
git config user.name

# 单独查看邮箱
git config user.email
```

**课程重点**：--global 参数表示全局生效，不加此参数仅对当前仓库生效。

## 二、创建本地仓库（初始化操作）

将本地文件夹转为Git可管理的仓库，生成隐藏的.git文件夹（仓库核心文件）

```bash
# 进入目标项目文件夹（路径替换为自己的项目路径）
cd 项目目录

# 初始化本地Git仓库
git init
```

## 三、核心操作：工作区 → 暂存区 → 本地仓库

武沛齐老师全程反复强调的Git三区结构，是Git操作的核心流程，必须掌握

### 1. 查看文件状态（高频使用）

```bash
git status
```

说明：显示文件处于工作区、暂存区还是已提交状态，红色=未add，绿色=已add未commit。

### 2. 文件添加到暂存区

```bash
# 添加单个指定文件到暂存区
git add 文件名（如：git add main.py）

# 添加当前目录下所有修改、新增文件到暂存区（最常用）
git add .

# 与git add . 功能一致，添加所有文件
git add *
```

### 3. 暂存区提交到本地仓库（生成版本）

```bash
git commit -m "提交说明注释"  # 注释必须写，说明本次提交的内容（如：新增登录功能）
```

### 4. 简化提交（武沛齐后期推荐，高效便捷）

已被Git追踪的文件（之前提交过的文件），可跳过add步骤，直接提交修改

```bash
git commit -am "提交说明注释"
```

## 四、查看提交历史（版本记录）

查看所有提交记录、版本号、提交人、提交时间，用于回退版本、查看修改记录

```bash
# 查看完整提交历史（详细信息：版本号、提交人、时间、注释）
git log

# 简洁一行显示提交历史（只显示版本号前7位+注释，最常用）
git log --oneline

# 查看最近n条提交记录（n替换为数字，如：查看最近3条）
git log --oneline -n 3

# 查看每次提交具体修改的内容（对比本次与上一次的差异）
git log -p
```

## 五、版本回退、撤销修改（课程高频考点）

武沛齐老师分4种场景详细讲解，覆盖所有撤销/回退需求，避免误操作

### 1. 场景1：工作区修改，未执行git add（撤销工作区修改）

```bash
# 旧版Git命令
git checkout -- 文件名

# 新版Git命令（推荐，更直观）
git restore 文件名
```

说明：撤销后，工作区修改会消失，恢复到上一次add/commit的状态。

### 2. 场景2：已执行git add（暂存区），未执行git commit（撤销暂存）

```bash
# 把暂存区的文件退回工作区，不删除工作区的修改
git reset HEAD 文件名
```

### 3. 场景3：已执行git commit（本地仓库），需要回退版本

```bash
# 回退到上一个版本（^ 表示上一个，两个^^表示上上一个）
git reset --hard HEAD^

# 回退到前n个版本（n替换为数字，如：回退前3个版本）
git reset --hard HEAD~n

# 根据版本号回退（最精准，版本号通过git log --oneline查看前7位）
git reset --hard 版本号前7位（如：git reset --hard a1b2c3d）
```

### 4. 场景4：回退后，想找回之前的版本（查看所有操作记录）

```bash
git reflog
```

说明：git log 看不到回退后的版本，git reflog 可查看所有操作记录，用于找回误回退的版本。

## 六、分支管理（武沛齐Git核心重点章节）

分支用于并行开发（如：主分支存稳定代码，开发分支写新功能），默认主分支为master/main（GitHub新仓库默认main）

### 1. 分支基础命令

```bash
# 查看所有本地分支（* 表示当前所在分支）
git branch

# 创建新分支（分支名自定义，如：dev、feature/login）
git branch 分支名

# 切换到指定分支
# 旧版
git checkout 分支名
# 新版（推荐）
git switch 分支名

# 创建并直接切换到新分支（最常用，一步完成）
git checkout -b 分支名
git switch -c 分支名

# 删除分支（必须先切换到非该分支，才能删除）
git branch -d 分支名

# 强制删除未合并的分支（慎用，未合并的修改会丢失）
git branch -D 分支名
```

### 2. 分支合并（将开发分支的代码合并到主分支）

```bash
# 1. 先切换到主分支（如：master/main）
git checkout master
# 2. 将目标分支（如：dev）的代码合并到当前主分支
git merge dev
```

### 3. 合并冲突（课程重点讲解）

当两个分支修改了同一文件的同一行内容，合并时会出现冲突，解决步骤如下：

1. 打开冲突文件，文件中会显示冲突标记（<<<<<<< HEAD、=======、>>>>>>> 分支名）
2. 手动修改冲突内容，删除冲突标记，保留需要的代码
3. 修改完成后，重新执行add和commit

```bash
# 冲突解决后，提交修改
git add .
git commit -m "解决分支合并冲突（说明：如：合并dev分支，修改main.py冲突）"
```

## 七、远程仓库（GitHub/Gitee，武沛齐后半程核心内容）

用于本地仓库与远程仓库（如GitHub）同步，实现多人协作、代码备份

### 1. 本地关联远程仓库

```bash
# 查看当前关联的远程仓库信息
git remote

# 查看远程仓库详细地址（origin是远程仓库的默认别名，可自定义）
git remote -v

# 添加远程仓库关联（origin为别名，地址替换为自己的远程仓库地址）
git remote add origin https://github.com/用户名/仓库名.git

# 修改已关联的远程仓库地址（如：更换远程仓库、地址变更）
git remote set-url origin 新的远程仓库地址

# 删除本地与远程仓库的关联
git remote remove origin
```

### 2. 本地仓库推送到远程仓库

```bash
# 第一次推送（-u 绑定上下游，后续推送可省略分支名）
git push -u origin master（或main，根据远程主分支名调整）

# 后续推送（已绑定上下游，直接推送）
git push origin master

# 推送指定分支到远程（如：推送dev分支）
git push origin 分支名（如：git push origin dev）
```

### 3. 克隆远程仓库到本地

将远程仓库的所有代码、版本记录，完整下载到本地（首次获取远程项目用）

```bash
git clone 远程仓库地址（如：git clone https://github.com/用户名/仓库名.git）
```

### 4. 远程仓库拉取最新代码

多人协作时，获取远程仓库的最新修改，同步到本地

```bash
# 拉取远程最新代码，并自动合并到当前本地分支（最常用）
git pull origin master（或当前分支名）

# 只下载远程最新代码，不自动合并（手动合并，避免冲突）
git fetch origin master
```

## 八、忽略文件 .gitignore（武沛齐必讲）

用于指定不需要Git追踪、不需要上传到远程仓库的文件/文件夹（如：缓存文件、依赖包）

操作步骤：在项目根目录新建 `.gitignore` 文件，写入以下内容（根据自己的项目调整）

```plain
# 忽略文件夹（末尾加/）
venv/          # Python虚拟环境
__pycache__/   # Python缓存文件
node_modules/  # Node.js依赖包

# 忽略指定后缀的文件
*.log          # 日志文件
*.tmp          # 临时文件
*.pyc          # Python编译文件
.env           # 环境变量文件

# 例外：不忽略某个文件（前面加!）
!main.py       # 不忽略main.py文件
```

说明：写入后，直接执行 git add .、git commit -m "添加.gitignore"、git push 即可生效。

## 九、标签 Tag（版本发布，武沛齐补充内容）

用于给重要的版本打标签（如：发布v1.0版本），方便后续快速定位到该版本

```bash
# 给当前最新提交打标签（标签名自定义，如：v1.0、v2.0.1）
git tag v1.0

# 给指定版本打标签（版本号通过git log --oneline查看）
git tag v1.0 版本号前7位

# 查看所有本地标签
git tag

# 删除本地标签
git tag -d v1.0

# 推送单个标签到远程仓库
git push origin v1.0

# 推送所有本地标签到远程仓库
git push origin --tags
```

## 十、武沛齐课程补充：常用进阶命令

课程中提到的高频进阶命令，提升操作效率

```bash
# 对比工作区和暂存区的差异（查看未add的修改内容）
git diff

# 对比暂存区和本地仓库的差异（查看已add未commit的修改内容）
git diff --cached

# 重命名/移动文件（Git会自动识别，无需删除再添加）
git mv 旧文件名 新文件名（如：git mv test.py demo.py）

# 删除文件，同时删除Git对该文件的追踪（彻底删除）
git rm 文件名
```

## 十一、按武沛齐讲课顺序：极简速记版（背诵用）

提炼核心命令，快速背诵，适合考前、面试复习

1. 配置：git config --global user.name/email
2. 初始化：git init
3. 看状态：git status
4. 提交三步：git add . → git commit -m ""
5. 看历史：git log --oneline / git reflog
6. 回退：git reset --hard HEAD^/版本号
7. 分支：git branch / checkout/switch / merge
8. 远程：git remote add / push / pull / clone
9. 撤销：git checkout -- / git restore / git reset HEAD