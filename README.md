

<div align="center">
  <img src="https://res.cloudinary.com/anuraghazra/image/upload/v1594908242/logo_ccswme.svg" width="100px" alt="GitHub Readme Stats" />
  <h1 style="font-size: 28px; margin: 10px 0;">GitHub Stats 可视化</h1>
  <p>使用 GitHub Actions 生成 GitHub 用户与仓库统计数据的可视化图表!</p>
</div>

<div align="center">
<a href="https://github.com/ByteTimes/github-stats">
<img src="https://github.com/ByteTimes/github-stats/blob/generated/overview.svg#gh-dark-mode-only" />
<img src="https://github.com/ByteTimes/github-stats/blob/generated/languages.svg#gh-dark-mode-only" />
<img src="https://github.com/ByteTimes/github-stats/blob/generated/overview.svg#gh-light-mode-only" />
<img src="https://github.com/ByteTimes/github-stats/blob/generated/languages.svg#gh-light-mode-only" />
</a>
</div>

## 项目背景
使用 GitHub Actions 生成 GitHub 用户与仓库统计数据的可视化图表。可视化内容可以包含私有仓库的数据，以及你参与贡献但并不拥有的仓库的数据。无需自建服务器即可定期根据最新统计重新生成图片。同样，由于分析代码是由用户自己通过 GitHub Actions 运行的，用户可以使用自己的 GitHub 访问令牌来收集外部服务无法访问的私有仓库统计数据。

生成的图片会在 GitHub 浅色主题与深色主题之间自动切换。

## 安装方式

### 生成属于自己的统计图片：
**复制本仓库、创建 GitHub API 令牌、把令牌添加到仓库、运行 Actions 工作流，然后获取图片。**

#### 一. 生成个人访问令牌
 创建一个具有 `read:user`、`user:email` 和 `repo` 权限的「经典（classic）」[个人访问令牌。](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)
 
   1. [前往「个人访问令牌（经典）」页面。](https://github.com/settings/tokens) 在新标签页中打开该链接，或按以下步骤操作。
      - 点击右上角的头像，在下拉菜单中选择 "Settings"（设置）。
      - 在左侧菜单中点击 "Developer settings"（开发者设置）。
      - 点击 "Personal access tokens"（个人访问令牌），然后在左侧菜单中选择 "Tokens (classic)"（经典令牌）。
   2. 点击右上角的 "Generate new token"（生成新令牌），然后在下拉菜单中选择 "Generate new token (classic)"（生成新令牌（经典））。
   3. 将过期时间设为 "none"（永不过期），除非你希望定期重新生成该令牌。
   4. 勾选 `read:user`、`user:email` 和 `repo` 权限。
      - 读取用户和仓库元数据以计算统计结果，需要 `read:user` 和 `repo` 权限。
      - 在本地克隆仓库计算改动代码行数时，要正确地将 commit 归属到用户，需要 `user:email` 权限。
   5. 点击底部绿色的 "Generate token"（生成令牌）按钮。
   6. **复制令牌并妥善保存。** 一旦丢失将无法再次查看，只能重新生成一个新的。我会把它连同 GitHub 账号信息一起保存在密码管理器里。
   7. 用户个人访问令牌可能需要一些时间才会生效。

#### 二. 复制一份本仓库
   
点击[此处](https://github.com/ByteTimes/github-stats/generate)复制一份本仓库。
   - 也可以点击页面左上方绿色的大按钮 "Use this template"（使用此模板），然后点击 "Create a new repository"（创建新仓库）。
   - 注意：这**不同于** Fork，因为它是全新复制一份，不会带上的提交历史。

#### 三. 创建Actions 工作流

1. 创建一个名为 `ACCESS_TOKEN` 的新仓库密钥（Repository secret），填入第一步得到的个人访问令牌。
   1. [点击此链接，前往你复制出的仓库的 "New secret"（新建密钥）页面。](../../settings/secrets/actions/new)
      - 如果该链接不可用，请从你复制出的仓库页面点击进入。
      - 也可以手动进入：
        1. 点击你复制出的仓库的 "Settings"（设置）。
        2. 点击左侧的 "Secrets and variables"（密钥与变量），然后在下拉菜单中选择 "Actions"。
        3. 在 "Actions secrets and variables" 页面上点击绿色的 "New repository secret"（新建仓库密钥）按钮。
   2. 将密钥命名为 `ACCESS_TOKEN`。
   3. 把第一步的个人访问令牌粘贴到大大的 "Secret"（密钥）文本框中。
2. （可选）添加其他密钥以进行更多配置。
   - 若要从汇总统计中排除某些仓库，请将它们以逗号分隔添加到名为 `EXCLUDE_REPOS` 的密钥中。
     - 若要让你复制出的这份仓库不出现在统计中，请把它加入此列表。
   - 若要从汇总统计中排除某些编程语言，请将它们以逗号分隔添加到名为 `EXCLUDE_LANGS` 的密钥中。
     - 语言名称不区分大小写，可以包含空格。
     - 语言名称可查看[命令行工具生成的本地统计文件](#列出所有语言)，或参考 [GitHub linguist 使用的语言列表](https://github.com/github-linguist/linguist/blob/537297cdae3ab05f8d5dd1c03627a5bd73707b19/lib/linguist/languages.yml)（GitHub 后端语言分析所依据的列表）。
   - `EXCLUDE_REPOS` 和 `EXCLUDE_LANGS` 的列表支持通配符（glob）模式。例如，要排除用户 "ByteTimes" 的所有仓库，可在 `EXCLUDE_REPOS` 中添加 `ByteTimes/*`。
   - 这些配置也可以直接写在 [Actions 工作流](.github/workflows/main.yml) 中，但如果你希望仓库名或语言保持私密，建议将它们设为密钥。
   - 其他配置选项可以通过直接编辑 [Actions 工作流](.github/workflows/main.yml)，以环境变量或命令行参数的形式设置。

#### 四. 运行工作流，生成图片

1. 前往 [Actions 页面](../../actions?query=workflow%3A"Generate+Stats+Images")，点击屏幕右侧的 "Run Workflow"（运行工作流）首次生成图片。
   - 图片每 24 小时自动重新生成一次，但也可以按上述方式手动运行工作流来重新生成。
2. 查看在 [`generated` 分支](tree/generated/) 上生成的图片。
   - [`overview.svg`](tree/generated/overview.svg) 文件。
   - [`languages.svg`](tree/generated/languages.svg) 文件。
3. 要把统计数据添加到你的 GitHub 个人主页 README，请将以下代码行复制粘贴到你的 Markdown 内容中。
   - 将下面链接中的 `[USERNAME]` 替换为你自己的用户名。
   ``` markdown
   ![](https://github.com/[USERNAME]/github-stats/blob/generated/overview.svg#gh-dark-mode-only)
   ![](https://github.com/[USERNAME]/github-stats/blob/generated/overview.svg#gh-light-mode-only)
   ![](https://github.com/[USERNAME]/github-stats/blob/generated/languages.svg#gh-dark-mode-only)
   ![](https://github.com/[USERNAME]/github-stats/blob/generated/languages.svg#gh-light-mode-only)
   [Created by `ByteTimes/github-stats`.](https://github.com/ByteTimes/github-stats)
   ```


## 免责声明

GitHub 统计 API 在某些情况下返回的结果并不准确：

- 修改的总代码行数可能偏高或偏低
  - GitHub 会把对 `package-lock.json` 这类文件的改动也计入其中，可能让行数以令人意外的方式膨胀
  - 另一方面，对于提交数超过 10,000 次的仓库，GitHub 拒绝统计其代码行数，因此对这些仓库的贡献完全不会反映在数据中
  - [GitHub 用于计算贡献者统计数据的 API 接口已不再可靠](https://github.com/orgs/community/discussions/192970)，因此我们改为自行计算：在本地克隆每个仓库，并用 `git` 命令行工具统计改动行数
    - 与 GitHub 的结果相比，我们计算的总数可能偏低，因为 GitHub 能正确地把由多位作者共同完成、最终由某一位作者 squash 合并的 Pull Request 中的贡献归属给各位作者
    - 对于使用未关联到账号的旧邮箱地址提交的 commit，GitHub 也能正确归属，而我们可能会漏掉
- 仓库访问量统计通常偏低，且许多来源站点未被记录
  - 如果你没有权限查看某个仓库的访问量，该仓库的访问量会被记为 0 —— 这种情况常见于你只提交过 Pull Request 的外部仓库
- 只统计有 commit 贡献的仓库，因此如果你只在某个仓库提过 Issue，它不会出现在统计中
  - 你自己创建并拥有的仓库，如果你从未提交过代码，或者提交时使用的邮箱未关联到你的 GitHub 账号，也可能不会被计入

如果计算出的数字看起来奇怪，请在本地运行命令行工具并导出 JSON 输出，以找出是哪些仓库以出乎意料的方式拉偏了统计结果。相关技巧见[下文](#分析数据)。

## 分析数据

在本地运行 `github-stats` 命令行工具（可在 [releases](https://github.com/ByteTimes/github-stats/releases/latest) 页面获取），通过 `--json-output-file` 命令行参数即可将原始统计数据导出为 JSON 文件。

``` bash
# Instructions for Linux. Change the filename at the end of the URL for macOS.
sudo curl \
    --location \
    --output '/usr/local/bin/github-stats' \
    'https://github.com/ByteTimes/github-stats/releases/latest/download/github-stats_x86_64-linux'
sudo chmod +x /usr/local/bin/github-stats

github-stats --version

github-stats --access-token [YOUR API KEY] --json-output-file stats.json --debug
```

然后，你可以把 JSON 文件导入自己喜欢的编程语言开始分析。我个人偏好在命令行中使用 [`jq`](https://github.com/jqlang/jq)。以下示例均假设 JSON 文件保存为 `stats.json`。


### 列出全部

列出所有仓库，按访问量从低到高排序（访问量最高的在最下面）。

``` bash
jq '.repositories | sort_by(.views) | del(.[].languages)' stats.json
```

在该命令中，可把 `.views` 替换为其他字段名（如 `.lines_changed` 或 `.stars`），以按该字段排序。命令中使用 `del()` 移除了 languages 字段，因为它会让输出显得杂乱、不易阅读。


### 列出所有语言

列出所有编程语言，按使用量从低到高排序（使用最多的在最下面）。

``` bash
jq --raw-output '
  [.repositories[].languages[]] 
    | group_by(.name) 
    | sort_by([.[].size] | add) 
    | .[] 
    | "\(.[0].name): \([.[].size] | add)"
' stats.json
```


## 项目状态

本项目目前处于积极维护状态（自用）。本项目所使用的 GitHub API 接口可用且保持不变，它就会继续正常工作。


## 相关项目

- 项目原代码来源于 [github-stats](https://github.com/jstrieb/github-stats))
- 使用 [GitHub Octicons](https://primer.style/octicons/) 以精确匹配 GitHub 界面风格
