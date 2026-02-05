# Git 工作流规范

## 分支策略

### 强制行为

- 必须维护 `master/main` 分支作为稳定版本分支
- 必须维护 `dev` 分支作为开发集成分支
- 功能开发必须从 `dev` 分支创建新的功能分支
- 修复 Bug 必须从 `master/main` 或 `dev` 分支创建修复分支
- 功能分支命名必须使用 `feat/功能描述` 格式
- Bug 修复分支命名必须使用 `fix/问题描述` 格式

### 禁止行为

- 严禁直接在 `master/main` 分支上进行开发
- 严禁在 `dev` 分支上进行未经验证的代码提交
- 严禁创建过多的并行分支，导致分支管理混乱
- 严禁长时间不合并或更新的孤立分支
- 严禁使用不具描述性的分支名称

## 提交消息规范

### 强制行为

- 提交消息必须遵循 Conventional Commits 格式
- 提交消息必须包含类型、可选的作用域和描述
- 提交消息必须使用英文撰写
- 提交消息的描述部分必须简洁明了，不超过 50 个字符
- 详细说明必须放在提交消息的主体部分，与描述部分用空行分隔

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

常见的 type 类型：

- `feat`: 新增功能
- `fix`: 修复 Bug
- `docs`: 仅文档变更
- `style`: 不影响代码含义的变更（空白、格式、缺少分号等）
- `refactor`: 代码重构，既不新增功能也不修复 Bug
- `perf`: 性能优化
- `test`: 添加或修改测试
- `chore`: 构建过程或辅助工具变动

### 禁止行为

- 严禁使用不符合 Conventional Commits 格式的提交消息
- 严禁使用模糊不清的描述（如 "修复了一些问题"、"更新了代码"）
- 严禁在提交消息中包含不相关的信息
- 严禁提交过于庞大或包含多个不相关更改的提交
- 严禁使用中文或其他非英文语言编写提交消息

## 代码合并流程

### 强制行为

- 功能开发完成后必须先同步 `dev` 分支的最新代码
- 必须通过 Pull Request/Merge Request 进行代码合并
- 代码合并前必须通过自动化测试和代码审查
- 合并完成后必须及时删除对应的功能分支或修复分支
- 合并操作必须使用 `--no-ff` 参数，保留完整的分支历史

### 禁止行为

- 严禁使用 `--force` 参数强制推送更改
- 严禁未经代码审查直接合并代码
- 严禁跳过自动化测试直接合并代码
- 严禁在存在未解决冲突的情况下合并代码
- 严禁使用快进合并（fast-forward merge），必须保留完整的分支历史

## 功能分支合并流程

### 强制行为

- 从 `dev` 分支创建新的功能分支：`git checkout -b feat/feature-name dev`
- 开发过程中定期推送到远程分支：`git push origin feat/feature-name`
- 功能开发完成后，切换到 `dev` 分支：`git checkout dev`
- 拉取 `dev` 分支最新代码：`git pull origin dev`
- 切换回功能分支：`git checkout feat/feature-name`
- 合并 `dev` 分支到功能分支：`git merge dev`
- 解决合并冲突（如果有）
- 推送更新到远程：`git push origin feat/feature-name`
- 创建 Pull Request/Merge Request 到 `dev` 分支
- 等待代码审查和 CI/CD 通过
- 合并 PR/MR 并删除功能分支

### 禁止行为

- 严禁在功能分支中包含与功能无关的代码更改
- 严禁在合并前不更新最新代码
- 严禁在未解决所有冲突的情况下提交 PR/MR
- 严禁在代码审查未通过的情况下强行合并
- 严禁合并后不删除废弃的功能分支

## 版本发布流程

### 强制行为

- 从 `dev` 分支创建发布分支：`git checkout -b release/x.y.z dev`
- 更新版本号和相关文档
- 提交更改：`git commit -m "chore(release): bump version to x.y.z"`
- 创建 Pull Request/Merge Request 到 `master/main` 分支
- 等待代码审查和 CI/CD 通过
- 合并 PR/MR 到 `master/main` 分支
- 在 `master/main` 分支上创建标签：`git tag -a vx.y.z -m "Version x.y.z"`
- 推送标签到远程：`git push origin vx.y.z`
- 将发布分支合并回 `dev` 分支：`git checkout dev && git merge release/x.y.z`
- 删除发布分支：`git branch -d release/x.y.z`

### 禁止行为

- 严禁在 `master/main` 分支上直接修改版本号
- 严禁跳过发布分支流程，直接从 `dev` 合并到 `master/main`
- 严禁发布未经充分测试的版本
- 严禁在发布过程中修改除版本号外的其他代码
- 严禁遗漏创建对应的发布标签

## Git Hooks 配置

### 强制行为

- 项目必须配置 Git Hooks 以确保代码质量
- 必须使用 husky 或类似工具管理 Git Hooks
- 必须在 `pre-commit` 钩子中执行代码 lint 和格式化检查
- 必须在 `pre-push` 钩子中执行单元测试和集成测试
- 必须确保 Git Hooks 在团队成员间保持一致

```bash
# 安装 husky
npm install husky --save-dev
yarn add husky --dev

# 初始化 husky
npx husky install
yarn husky install

# 添加 pre-commit 钩子
npx husky add .husky/pre-commit "npx eslint . --ext .ts,.tsx"
npx husky add .husky/pre-commit "npx prettier --check ."

# 添加 pre-push 钩子
npx husky add .husky/pre-push "npm test"
```

### 禁止行为

- 严禁不配置 Git Hooks
- 严禁禁用或绕过 Git Hooks 进行代码提交
- 严禁在 Git Hooks 中执行耗时过长或不必要的操作
- 严禁在团队成员间使用不一致的 Git Hooks 配置
- 严禁在 Git Hooks 中包含可能导致数据丢失的操作

## 日常开发实践

### 强制行为

- 每天开始工作前必须拉取最新代码：`git pull origin branch-name`
- 开发过程中必须频繁提交，每次提交只包含相关的更改
- 提交前必须检查更改是否符合项目规范
- 大型功能必须拆分为多个较小的、可管理的提交
- 本地分支必须定期与远程分支同步

### 禁止行为

- 严禁长时间不提交代码或不推送到远程
- 严禁提交包含敏感信息（如 API 密钥、密码）的代码
- 严禁提交未通过 lint 和格式化检查的代码
- 严禁提交未通过测试的代码
- 严禁忽视 Git 提示或警告信息

## 代码审查流程

### 强制行为

- 必须遵循 <mcfile name="code-quality.md" path="./code-quality.md"></mcfile> 中定义的代码审查规范
- 代码合并前必须通过自动化测试和代码审查
- 代码审查通过后，由审查者负责合并代码

### 禁止行为

- 严禁不进行代码审查就合并代码

## 标签管理

### 强制行为

- 必须使用语义化版本号（Semantic Versioning）创建标签
- 标签命名必须遵循 `vx.y.z` 格式
- 每个发布版本必须创建对应的标签
- 标签必须与 `master/main` 分支上的特定提交关联
- 标签必须推送到远程仓库，确保团队成员共享

```bash
# 创建标签
git tag -a v1.0.0 -m "Version 1.0.0"

# 推送标签到远程
git push origin v1.0.0

# 查看所有标签
git tag -l

# 删除本地标签
git tag -d v1.0.0

# 删除远程标签
git push origin --delete v1.0.0
```

### 禁止行为

- 严禁使用非语义化版本号创建标签
- 严禁创建与代码变更无关的标签
- 严禁删除已发布版本的标签
- 严禁创建重复或冲突的标签
- 严禁忘记将标签推送到远程仓库

## 冲突解决

### 强制行为

- 必须仔细分析冲突的原因
- 解决冲突时必须理解相关代码的含义
- 解决冲突后必须进行测试验证
- 复杂冲突必须与相关开发者沟通后再解决
- 必须避免在合并过程中多次解决相同的冲突

### 禁止行为

- 严禁强行解决冲突而不理解代码的含义
- 严禁在解决冲突后不进行测试
- 严禁在解决冲突时引入新的 Bug
- 严禁不与相关开发者沟通就解决复杂冲突
- 严禁在合并过程中多次解决相同的冲突

---

所有团队成员必须严格遵守本规则中的强制行为要求，并避免使用所有被禁止的实践。Git 工作流必须在整个项目生命周期中保持规范，以确保代码的质量、安全性和团队协作效率。
