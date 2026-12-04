# Rin-New 部署教程

一份照着做就能上线的清单：Fork 仓库、创建 Cloudflare 凭据、填好仓库里的 Secrets 与 Variables、跑一次 Build，最后把域名指过去。

- 前置账号：GitHub、Cloudflare（免费版即可）
- 流程：6 步 + 验收
- 预计耗时：10–15 分钟

## 开始之前

整套流程都在浏览器里完成，不需要本地安装任何环境。开始前确认三件事：

- 一个 GitHub 账号：用来 Fork 仓库，并存放后面的部署配置。
- 一个 Cloudflare 账号：免费版即可，Worker 与数据库都建在这个账号下。
- 大约 10–15 分钟：其中大部分时间是在等 Actions 跑完。

运行示例
![image.png](https://jxx.one/api/blob/images/6dc3527dafe6adb2d3cb36ba0ac556df900987b3.png#blurhash=LBR%7B%23%3Ft7%25M%25M%7EqR*Rjoft7t7ogj%5B&width=915&height=909)

![image.png](https://jxx.one/api/blob/images/f35eff6b96a0455022df2f85e902796f4dd987fd.png#blurhash=LCRyvo-%3B%25M_3%7Eqs%3AWBRj%25LofM%7BM%7B&width=1920&height=919)


## 01 Fork 仓库

先把仓库复制一份到你自己的 GitHub 账户。之后所有配置都写在副本里，不会影响原仓库。

1. 打开 [Rin-New 仓库](https://github.com/jxx-one/Rin-New) 的 GitHub 页面。
2. 点击页面右上角的 **Fork** 按钮。
3. **Owner** 选择自己的个人账户，其余选项保持默认，点击 **Create fork**。

![image.png](https://jxx.one/api/blob/images/b8bebd93abc097f760976a9480540fe5d843b270.png#blurhash=LKS6Svxuxu-%3B%7Eqj%5Bayj%5B_2t7RjWB&width=206&height=63)


> **提示**：Fork 完成后浏览器会跳到 `你的用户名/Rin-New`，接下来所有设置都在这个仓库里做。

## 02 创建 Cloudflare 凭据

部署需要两个值：`API Token` 与账号 ID（`Account ID`）。它们稍后分别填进 `CLOUDFLARE_API_TOKEN` 和 `CLOUDFLARE_ACCOUNT_ID`。

1. 登录 Cloudflare 控制台，创建一个 API Token。
2. 顺手记下账号 ID，和 Token 一起保存，下一步要用。
3. ID 随意点击一个自己绑定的域名，进入后在右侧（需要向下滑动一段距离）可以找到`账户ID`

![image.png](https://jxx.one/api/blob/images/dd799715b3d58d1ea7b039799702c6733512df4e.png#blurhash=LHSY%7EyogIUx%5D%7EqM%7BRjWA-%3BRkWBRj&width=1792&height=777)


## 03 配置 Secrets

进入你 Fork 出来的仓库，按下面的路径新建 Secrets。每一项都要点一次 **New repository secret** 单独添加。

**Settings → Secrets and variables → Actions → New repository secret**

![image.png](https://jxx.one/api/blob/images/2dfcc6f84e0301e5411c2e8cd68b80e41cd68d33.png#blurhash=LAS%24ow%3Fb%25f_3%7EqoetRWBRkRitRay&width=1708&height=854)


以下七项，名称必须与表格完全一致：

| Secret 名称 | 值 | 是否必填 |
| --- | --- | --- |
| `ADMIN_USERNAME` | 管理员用户名 | 必填 |
| `ADMIN_PASSWORD` | 管理员密码 | 必填 |
| `CLOUDFLARE_API_TOKEN` | 上一步创建的 Cloudflare API Token | 必填 |
| `CLOUDFLARE_ACCOUNT_ID` | Cloudflare 账号 ID | 必填 |
| `JWT_SECRET` | 任意一串随机字符串，用于加密 | 必填 |
| `RIN_GITHUB_CLIENT_ID` | OAuth Apps 的 ID | 可选 |
| `RIN_GITHUB_CLIENT_SECRET` | OAuth Apps 的密钥 | 可选 |

> **提示**：最后两项只在启用 GitHub OAuth 登录时需要，不启用可以不配置。

## 04 配置 Variables

网站名称、描述、RSS、R2 存储这些不属于机密的配置放在 Variables 里，入口就在上一节的相邻标签。

**Settings → Secrets and variables → Variables → New repository variable**

![image.png](https://jxx.one/api/blob/images/7a07c1a5b9fdf13ec8a1a14afee3908770c0424b.png#blurhash=LAS%24ov%5E%2Bx%5D_3_NfkkCt7RkRjR*t7&width=1920&height=919)


| Variable 名称 | 值 | 是否必填 |
| --- | --- | --- |
| `WORKER_NAME` | `rin-new` | 值固定，必填 |
| `DB_NAME` | `rin-new` | 值固定，必填 |
| `NAME` | 网站名称 | 可选 |
| `DESCRIPTION` | 网站描述 | 可选 |
| `R2_BUCKET_NAME` | Cloudflare R2 对象存储的存储桶名称 | 可选 |
| `S3_ACCESS_HOST` | 图片访问域名 | 可选 |
| `RSS_ENABLE` | RSS 开关：`true` 开启，`false` 关闭 | 可选 |
| `RSS_TITLE` | RSS 标题 | 可选 |
| `RSS_DESCRIPTION` | RSS 描述 | 可选 |

> **提示**：`WORKER_NAME` 与 `DB_NAME` 决定 Worker 和数据库的名字。除非有命名要求，保持默认的 `rin-new` 即可。

## 05 运行 Build 工作流

配置填完，手动触发一次构建。Actions 会读取 Secrets 与 Variables，把站点部署到 Cloudflare。

1. 进入仓库顶部的 **Actions** 标签页。
2. 左侧列表里选中 **Build** 工作流。
3. 右侧点击 **Run workflow**，分支保持 `main`，再点一次 **Run workflow** 开始执行。

![image.png](https://jxx.one/api/blob/images/4267941317d2c9e272d90f99b3e923fdcc9246a8.png#blurhash=L7S%3FDW%7EqMx%7Eq%7EqoMV%3FoLIUV%5BM%7BRj&width=1920&height=919)


> **提示**：首次运行完成后，Cloudflare 账号下就会出现对应的 Worker；之后的代码更新同样由这个工作流执行。

## 06 绑定自定义域名

部署完成后，服务已经可以通过 Cloudflare 分配的地址访问。想换成自己的域名，在这里加上。

1. 打开 Cloudflare 控制台，进入 **Workers 和 Pages**。
2. 找到这次部署的服务，在它的域名设置里添加自己的域名即可。

![image.png](https://jxx.one/api/blob/images/7c7f107db706d0010e3b3764fc28bd6c1c03f8e1.png#blurhash=LCSigQ-%3BIU-%3B%7EqxtWBofNIWBj%5DWB&width=1920&height=919)


> **注意**：域名通常需要已经托管在同一个 Cloudflare 账号下，添加后才能完成解析。

## 部署之后的检查

全部做完，按这几条过一遍，能省下后面排查的时间。

- Cloudflare 的 **Workers 和 Pages** 里能看到这次部署的服务。
- 打开分配到的域名或刚绑定的自定义域名，博客首页正常显示。
- 用 `ADMIN_USERNAME` 与 `ADMIN_PASSWORD` 能登录后台。
- 需要上传图片时，`R2_BUCKET_NAME` 与 `S3_ACCESS_HOST` 都已填写。
- 需要 RSS 输出时，`RSS_ENABLE` 的值为 `true`。

