[![使用 LinkedIn 爬虫工具 API 抓取 LinkedIn 数据：个人资料、公司、职位和帖子。按 URL、姓名和关键词采集或发现数据。免费开始使用。](.github/banner.png)](https://www.bright.cn/products/web-scraper/linkedin?utm_source=github)

# 适用于 Node.js 和 JavaScript 的 LinkedIn 抓取工具

[![实时检查](https://github.com/bright-cn/linkedin-scraper-node/actions/workflows/live.yml/badge.svg)](https://github.com/bright-cn/linkedin-scraper-node/actions/workflows/live.yml) [![上次验证](https://img.shields.io/badge/last%20verified-4%20Nov%202026-brightgreen)](https://github.com/bright-cn/linkedin-scraper-node/actions/workflows/live.yml) <!-- verified: rewritten by the daily run -->

[快速入门](#如何使用-nodejs-抓取-linkedin-数据) · [无需登录](#无需登录即可抓取-linkedin) · [CLI](#批量-linkedin-个人资料爬虫-cli) · [端点](#抓取-linkedin-个人资料公司职位和帖子) · [数据](#linkedin-个人资料数据字段json) · [错误](#linkedin-爬虫错误) · [MCP 和 Claude Code](#linkedin-mcp-服务器和-claude-code-技能) · [免费积分](#这个-linkedin-抓取工具免费吗) · [文档](https://docs.brightdata.com/products/scrapers/linkedin/introduction) · [支持](#支持)

使用 JavaScript 将 LinkedIn 个人资料、公司、职位和帖子获取为 JSON。无需登录 LinkedIn，也无需浏览器。基于 [Bright Data LinkedIn 爬虫工具 API](https://www.bright.cn/products/web-scraper/linkedin?utm_source=github) 构建。

使用 [Bright Data JavaScript SDK](https://github.com/bright-cn/bright-data-sdk-js)。完整 API 文档：[LinkedIn 爬虫工具 API](https://docs.brightdata.com/products/scrapers/linkedin/introduction)。

此外还提供：用于个人资料的单命令 CLI，以及完全不需要 JavaScript 的 [Bright Data CLI](#linkedin-mcp-服务器和-claude-code-技能)。

LinkedIn 个人资料数据属于个人数据。请按照适用于你的法律使用：[Bright Data 合规说明](https://www.bright.cn/legal-governance)。

## 如何使用 Node.js 抓取 LinkedIn 数据

需要 Node 20 或更高版本。此软件包使用 ESM，因此请使用 `import`，而不是 `require`。

```bash
npm install @brightdata/sdk
export BRIGHTDATA_API_TOKEN=YOUR_API_KEY
```

从 [Bright Data 控制面板](https://www.bright.cn/cp/setting/users)获取令牌。此 SDK 不会读取 `.env` 文件；Node 可通过 `node --env-file=.env yourscript.mjs` 为其加载该文件。

或者跳过令牌。运行一次 `npx -p @brightdata/cli bdata login`：它会打开浏览器，此后 SDK 会自动找到存储的凭据，供你以及在该终端中工作的任何编码智能体使用。智能体无法点击完成登录，因此你需要先自行操作。

还没有账户？[创建账户](https://www.bright.cn/cp/start)；新账户[每月可获得 5,000 免费积分](https://docs.brightdata.com/general/account/billing-and-pricing/free-tier)。

```javascript
import { bdclient } from "@brightdata/sdk";

const client = new bdclient({ autoCreateZones: false });
const job = await client.scrape.linkedin.collectProfiles(
  ["https://www.linkedin.com/in/satyanadella/"],
  { async: true, includeErrors: true },
);
const result = await job.toResult({ pollTimeout: 600_000 });
if (!result.success) throw new Error(`${result.status}: ${result.error}`);
const [profile] = result.data;
console.log(profile.name, "|", profile.position);
console.log(profile.followers, "followers,", profile.connections, "connections");
await client.close();
```

```
Satya Nadella | Chairman and CEO at Microsoft
12172205 followers, 500 connections
```

通常不到一分钟：API 会运行任务，而 `toResult` 会等待任务完成。每个个人资料消耗一个[积分](https://www.bright.cn/pricing/web-scraper)。

该代码片段中的三项设置并非可选。

`autoCreateZones: false` 可阻止 SDK 在启动时创建区域。这些区域用于网络解锁器和 SERP，即此爬虫工具从不涉及的另外两款 Bright Data 产品。没有付款方式的账户无法创建区域。

`includeErrors: true` 会让 API 将无效个人资料报告为一行。没有该参数时，这一行会被丢弃，你将得不到任何结果。

`async: true` 会让 `collectProfiles` 返回任务，而不是使用会在一分钟后放弃的同步端点。

`pollTimeout` 的单位是毫秒，而不是秒。从 Python 示例复制的数值会在首次状态检查前过期。

## 无需登录即可抓取 LinkedIn

LinkedIn 爬虫工具 API 不需要 LinkedIn 账户，也不需要登录 LinkedIn。唯一凭据是 Bright Data API 密钥，可将其设置为 `BRIGHTDATA_API_TOKEN` 或通过 `bdata login` 存储。

## 批量 LinkedIn 个人资料爬虫 CLI

此代码仓库中的命令可一次为多个个人资料运行 Node.js 快速入门，并写入一个 JSON 文件。

```bash
npm install -g github:bright-cn/linkedin-scraper-node
linkedin-scraper satyanadella reidhoffman
```

```
Fetching 2 LinkedIn profiles: satyanadella, reidhoffman
One job for all of them, usually one to three minutes. One credit per profile.
asking  2 profiles...
got     satyanadella: 34 fields (Satya Nadella)
got     reidhoffman: 38 fields (Reid Hoffman)

Saved 2 of 2 profiles as JSON to linkedin.json
```

它既可以接受个人资料 URL，也可以接受 URL 中的 slug，因此 `linkedin-scraper https://www.linkedin.com/in/satyanadella/` 的效果相同。

在终端中，`asking` 行会被以下内容原地更新，以便你查看任务是否正在运行以及已经运行了多长时间：

```
⠹ 2 profiles 0:01:12
```

```
--out PATH   output file, default linkedin.json
```

你请求的所有个人资料都会放入一个任务。API 按记录而非任务计费，而且无论任务包含一个 URL 还是十个 URL，都需要一到三分钟，因此十个个人资料的等待时间与一个相同。

也可以导入它而不是运行它，从而为每个个人资料获取 `ok` 和 `error`，而不是原始行。`scrape` 不会因为某个无效个人资料而拒绝；读取 `profile` 前请先检查 `ok`：

```javascript
import { scrape } from "@brightdata/linkedin-scraper-node";

for (const outcome of await scrape(["satyanadella", "zz-not-a-real-profile-zz"])) {
  if (outcome.ok) {
    console.log(`${outcome.slug}: ${outcome.profile.name}`);
  } else {
    console.log(`${outcome.slug} failed: ${outcome.error}`);
  }
}
```

```
satyanadella: Satya Nadella
zz-not-a-real-profile-zz failed: The profile is hidden or private.
```

## 抓取 LinkedIn 个人资料、公司、职位和帖子

该命令覆盖下表第一行。SDK 的其余 LinkedIn 功能对应其他各行，详见 [LinkedIn 爬虫工具 API 文档](https://docs.brightdata.com/products/scrapers/linkedin/introduction)。下面的每个代码片段都完整可用，只需要 `@brightdata/sdk`：可直接原样粘贴。它们都会在每周一的 Actions 中运行，另有规模较小的检查每隔一天运行一次，顶部徽章显示最新结果。

| 你已有 | 你想要 | 调用 |
| --- | --- | --- |
| 个人资料 URL | 该个人资料 | `collectProfiles([url], { async: true, includeErrors: true })` |
| 姓氏和名字 | 匹配的个人资料 | `discoverProfiles([{ first_name, last_name }], …)`，请参阅下方说明 |
| 公司 URL | 该公司 | `collectCompanies([url], { async: true, includeErrors: true })` |
| 职位 URL | 该职位发布 | `collectJobs([url], { async: true, includeErrors: true })` |
| 关键词和地点 | 匹配的职位发布 | `discoverJobs([{ location, keyword }], …)` |
| 帖子 URL | 该帖子 | `collectPosts([url], { async: true, includeErrors: true })` |
| 个人资料 URL | 该人员的帖子 | `discoverUserPosts([{ url }], …)` |
| 公司 URL | 该公司的帖子 | `discoverCompanyPosts([{ url }], …)` |

它们都挂载在 `client.scrape.linkedin` 下。

`discoverProfiles` 接受 `{ first_name, last_name }`，而不是 URL。它是按姓名进行人员搜索。此 README 会说明该功能存在，但不会用真实人物进行演示。

这里没有基于固定职位 URL 构建的示例。职位发布会关闭，如果代码片段固定使用该 URL，它就会在职位关闭的那一周变红。请按照表格所示，改为按关键词和地点发现职位。

这些调用全部是异步任务。API 会触发任务，SDK 会进行轮询，并在任务就绪时返回调用结果。因此每次调用需要一到三分钟。API 的[同步端点](https://docs.brightdata.com/api-reference/scrapers/synchronous-requests)仅支持原始 HTTP，最多 20 个 URL，时间限制为一分钟。

四个短名称 `profiles`、`companies`、`jobs` 和 `posts` 会在一次调用中完成触发、轮询和获取，并返回 `ScrapeResult`。名称为 `collect` 和 `discover` 的方法会返回需要你自行轮询的 `ScrapeJob`。只有第二组可以传入 `includeErrors`。必须区分无效个人资料和空个人资料的运行需要使用该参数。

### 在一个任务中抓取多个 LinkedIn 个人资料

URL 数组只会创建一个任务，而不是每个个人资料各创建一个。

```javascript
import { bdclient } from "@brightdata/sdk";

const client = new bdclient({ autoCreateZones: false });
const job = await client.scrape.linkedin.collectProfiles(
  [
    "https://www.linkedin.com/in/satyanadella/",
    "https://www.linkedin.com/in/reidhoffman/",
  ],
  { async: true, includeErrors: true },
);
const result = await job.toResult({ pollTimeout: 600_000 });
if (!result.success) throw new Error(`${result.status}: ${result.error}`);
for (const profile of result.data) {
  console.log(profile.name, "|", profile.city ?? "no city", "|", profile.followers, "followers");
}
await client.close();
```

```
Reid Hoffman | United States | 2792708 followers
Satya Nadella | Redmond, Washington, United States | 12172206 followers
```

返回行不保证顺序。请使用 `input_url` 将其与你请求的内容对应起来，不要按位置匹配。

### 立即触发，稍后获取

对于数量超过几个的个人资料，不要让进程阻塞一小时。触发任务、保存快照 ID，并在就绪后获取。快照可在 30 天内下载。

```javascript
import { bdclient } from "@brightdata/sdk";

const client = new bdclient({ autoCreateZones: false });
const job = await client.scrape.linkedin.collectProfiles(
  ["https://www.linkedin.com/in/satyanadella/"],
  { async: true, includeErrors: true },
);
console.log("snapshot:", job.snapshotId);
await job.wait({ pollInterval: 5_000, pollTimeout: 600_000 });
console.log("status:", await job.status());
const [record] = await job.fetch();
console.log("fetched:", record.name, "|", record.current_company_name);
await client.close();
```

```
snapshot: sd_mu52fz8odk79uf5we
status: ready
fetched: Satya Nadella | Microsoft
```

`ScrapeJob` 还提供 `download()` 用于将快照写入磁盘，并提供 `cancel()` 用于停止任务。

### 抓取 LinkedIn 公司页面

```javascript
import { bdclient } from "@brightdata/sdk";

const client = new bdclient({ autoCreateZones: false });
const job = await client.scrape.linkedin.collectCompanies(
  ["https://www.linkedin.com/company/bright-data/"],
  { async: true, includeErrors: true },
);
const result = await job.toResult({ pollTimeout: 600_000 });
if (!result.success) throw new Error(`${result.status}: ${result.error}`);
const [company] = result.data;
console.log(company.name, "|", company.employees_in_linkedin, "employees on LinkedIn");
await client.close();
```

```
Bright Data | 407 employees on LinkedIn
```

### 按关键词和地点抓取 LinkedIn 职位

`location` 为必填项。`keyword`、`company`、`time_range`、`job_type`、`experience_level` 和 `remote` 为可选项。

```javascript
import { bdclient } from "@brightdata/sdk";

const client = new bdclient({ autoCreateZones: false });
const job = await client.scrape.linkedin.discoverJobs(
  [{ location: "London", keyword: "data engineer", time_range: "Past week" }],
  { async: true, includeErrors: true, limitPerInput: 5 },
);
const result = await job.toResult({ pollTimeout: 900_000 });
if (!result.success) throw new Error(`${result.status}: ${result.error}`);
for (const posting of result.data.slice(0, 3)) {
  console.log(posting.job_title, "|", posting.company_name, "|", posting.job_location);
}
await client.close();
```

```
Data Engineer | FDJ UNITED | London Area, United Kingdom
Senior Data Engineer | Firstup | London, England, United Kingdom
Data Engineer | General Atlantic | London Area, United Kingdom
```

职位发现按行计费，每行一个积分，而宽泛的筛选条件可能匹配数千条职位发布。`limitPerInput` 可设置上限。上述调用恰好返回了 5 条。

请同时传入 `async: true`。如果没有该键，选项会在请求前被移除且不会报错，任务将不设上限地运行（[sdk-js#36](https://github.com/brightdata/sdk-js/issues/36)）。SDK 的 `DiscoverOptions` 类型要求省略 `async`，因此带类型的调用反而会让你承担费用。

## LinkedIn 个人资料数据字段（JSON）

大多数人希望从个人资料中获取的字段：

```
name  position  city  current_company_name  followers  connections  experience
```

代码没有硬编码任何字段列表。API 返回的所有内容都会写入 `result.data`，以及该命令生成的文件中。

API 在架构中使用 `pii: true` 将其中 8 个字段标记为个人数据：`id`、`name`、`about`、`url`、`input_url`、`linkedin_id`、`first_name` 和 `last_name`。请读取该标记，不要自行维护列表。

<!-- fields:start -->
<details>
<summary>全部 47 个字段及其类型和说明</summary>

每天通过 `client.datasets.linkedinProfiles.getMetadata()` 根据数据集架构重新生成，因此不会过时。个人资料会包含适用于它的字段：示例文件包含这 47 个字段中的 32 个，此外还有架构中未列出的 `timestamp` 和 `input`。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | 文本 | 个人数据。该人员 LinkedIn 个人资料的唯一标识符 |
| `name` | 文本 | 个人数据。个人资料名称 |
| `city` | 文本 | 用户的地理位置 |
| `country_code` | 文本 | 用户的地理位置 |
| `position` | 文本 | 个人资料当前的职位或职务 |
| `about` | 文本 | 个人数据。简洁的个人资料摘要。在某些情况下，网站只显示以“…”结尾的截断版本，而我们采集的就是该版本 |
| `posts` | 数组 | 包含与用户最近发布的 LinkedIn 帖子有关的信息。通常包括帖子标题、创建日期、帖子 URL 链接等 |
| `groups` | 数组 | 该个人资料加入的 LinkedIn 群组 |
| `current_company` | 对象 | 提供用户当前职业职位的信息。通常包括公司名称、用户职务、公司 ID 以及公司所属行业或领域 |
| `experience` | 数组 | 包含用户职业经历的信息。通常包括用户职务、任职时长、公司所在地、开始和结束日期、公司名称、公司个人资料 URL 链接等 |
| `url` | URL | 个人数据。直接链接到 LinkedIn 个人资料的 URL |
| `people_also_viewed` | 数组 | 提供一份 LinkedIn 个人资料列表，查看过该用户个人资料的用户也查看过这些资料 |
| `educations_details` | 文本 | 提供用户教育背景的信息 |
| `education` | 数组 | 提供用户教育背景的信息。通常包括学位、开始和结束年份、专业领域等 |
| `recommendations_count` | 数字 | 用户收到的推荐总数 |
| `avatar` | URL | 指向 LinkedIn 用户头像的 URL |
| `courses` | 数组 | 包含用户参加过的课程或教育项目的信息 |
| `languages` | 数组 | 包含用户对不同语言熟练程度的信息 |
| `certifications` | 数组 | 许可证和认证 |
| `recommendations` | 数组 | 用户从 LinkedIn 联系人或同事处收到的推荐 |
| `volunteer_experience` | 数组 | 包含与用户志愿工作相关的信息 |
| `followers` | 数字 | 关注该个人资料的用户/公司数量 |
| `connections` | 数字 | 该个人资料拥有的联系人数量 |
| `current_company_company_id` | 文本 | 个人资料最新/当前公司的 ID |
| `current_company_name` | 文本 | 个人资料最新/当前公司的名称 |
| `publications` | 数组 | 已发表的作品或演示文稿 |
| `patents` | 数组 | 已申请或已获批的专利 |
| `projects` | 数组 | 职业或学术项目 |
| `organizations` | 数组 | 专业组织会员资格 |
| `location` | 文本 | 用户的地理位置 |
| `input_url` | URL | 个人数据。启动抓取流程时输入的 URL |
| `linkedin_id` | 文本 | 个人数据。LinkedIn 个人资料标识符 |
| `activity` | 数组 | 用户与帖子有关的任何活动 |
| `linkedin_num_id` | 文本 | 数字形式的 LinkedIn 个人资料 ID |
| `banner_image` | URL | 横幅图片 |
| `honors_and_awards` | 数组 | 获得的奖项和荣誉 |
| `similar_profiles` | 数组 | 与当前个人资料相似的资料 |
| `default_avatar` | 布尔值 | 头像图片是否为默认的空头像 |
| `memorialized_account` | 布尔值 | 表示账户是否已被设为纪念账户的布尔值 |
| `bio_links` | 数组 | 添加到个人简介的外部链接 |
| `first_name` | 文本 | 个人数据。用户的名字 |
| `last_name` | 文本 | 个人数据。用户的姓氏 |
| `urn_id` | 文本 | LinkedIn 使用的统一资源名称（URN） |
| `urn` | 文本 | 统一资源名称 |
| `influencer` | 布尔值 | 个人资料是否标记为影响力人士的指示信息 |
| `fsd_profile_id` | 文本 | FSD 个人资料 ID |
| `backfilled_columns` | 对象 | 表示是否已回填固定列。键为列名，值为 true/false。 |

</details>
<!-- fields:end -->

<details>
<summary>来自 <code>linkedin-scraper satyanadella</code> 的真实输出文件开头</summary>

```json
{
  "generated_at": "2026-09-17T05:07:02.996Z",
  "profiles": [
    {
      "slug": "satyanadella",
      "profile": {
        "id": "satyanadella",
        "name": "Satya Nadella",
        "city": "Redmond, Washington, United States",
        "country_code": "US",
        "position": "Chairman and CEO at Microsoft",
        "about": "As chairman and CEO of Microsoft, I define my mission and that of my company as empowering every person and every organization on the planet to achieve more.",
        "posts": [
          {
            "title": "How do we build a frontier intelligence ecosystem?",
            "attribution": "Great to be back at Microsoft Build today. For us, it is not about any one piece of technology or even the platform.",
            "img": "https://media.licdn.com/dms/image/v2/D5612AQEiPOCznzusVw/article-cover_image-shrink_720_1280/B56ZnaEmAPHAAI-/0/1760300263776?e=2147483647&v=beta&t=wFogtGsELbNXfbXZIw37bNUzyYGF8CNcMpj-BMIKqpI",
            "link": "https://www.linkedin.com/pulse/how-do-we-build-frontier-intelligence-ecosystem-satya-nadella-73jhc",
            "created_at": "2026-06-02T00:00:00.000Z",
  ...
```

完整文件包含一个个人资料及其所有字段，位于 [examples/sample_output.json](examples/sample_output.json)。

</details>

## LinkedIn 爬虫错误

| 你看到的内容 | 含义 |
| --- | --- |
| `API token required but not found.` | 退出码 2，在任何请求发出前出现。请设置令牌。 |
| `failed  slug: ...` | 退出码 1。没有该个人资料，通常是 slug 中有拼写错误。 |
| `failed  slug: the API returned no row for this profile` | 退出码 1。任务返回时没有该输入对应的行。请重新运行。 |
| `failed  slug: Polling timed out after 605s for sd_...` | 退出码 1。请求在 600 秒后放弃。API 偶尔响应缓慢时会出现这种情况。请重新运行。 |

任何失败都会以退出码 1 退出，因此可以安全地将运行结果用作脚本的执行门槛。

在 SDK 中，相同情况如下所示：

| 你看到的内容 | 含义 |
| --- | --- |
| `AuthenticationError: No API token found.` | 任何位置都没有令牌：选项、环境和 CLI 登录中均未提供。 |
| 状态为 401 的 `APIError` | 令牌已设置，但不正确。 |
| `result.success` 为 `false`，`result.status` 为 `"timeout"` | SDK 已放弃等待。请提高 `pollTimeout`（单位为毫秒），或重新运行。 |
| `result.data` 中带有 `error` 键的一行 | 当你请求 `includeErrors` 时，API 针对其中一个输入返回的结果。其他行不受影响。 |
| 本应出现错误，但返回零行 | 你没有传入 `includeErrors: true`，因此 API 丢弃了本可说明原因的行。 |

## LinkedIn MCP 服务器和 Claude Code 技能

无需 JavaScript，也无需安装任何内容。粘贴以下两行；第一行会打开一次浏览器，也可以在 SSH 和 CI 中使用 `bdata login --device`：

```bash
npx -p @brightdata/cli bdata login
npx -p @brightdata/cli bdata pipelines run gd_l1viktl72bvl7bjuj0 collect_by_url "https://www.linkedin.com/in/satyanadella/"
```

这是 CLI 0.4.0 的语法；旧的 `bdata pipelines linkedin_person_profile` 形式已在该版本中移除。`bdata pipelines search linkedin` 可查找爬虫 ID。LinkedIn 对应的 ID 为 `gd_l1viktl72bvl7bjuj0`（个人资料）、`gd_l1vikfnt1wgvvqz95w`（公司）、`gd_lpfll7v5hcqtkxl6l`（职位）、`gd_lyy3tktm25m4avu764`（帖子）和 `gd_m8d03he47z8nwb5xc`（人员搜索），全部使用 `collect_by_url` 方法。`bdata pipelines info <id> collect_by_url` 会列出爬虫工具的输入字段。每个命令都接受 URL、输出 JSON，并且每条记录消耗一个积分。

`npx skills add brightdata/skills` 会将这些命令和文档教给 Claude Code、Cursor 和 Codex，此后便可使用自然语言操作。完整指南：[为你的编码智能体使用 Bright Data](https://docs.brightdata.com/quickstart-coding-agent)。

没有终端，要用于托管式助手？[Bright Data MCP 服务器](https://github.com/bright-cn/brightdata-mcp#which-tool-to-use)的 `social` 组中提供 LinkedIn 工具，除非你明确请求，否则该组默认关闭：

    https://mcp.brightdata.com/mcp?token=YOUR_API_TOKEN&groups=social

智能体还可以自行开设账户，无需填写注册表单：[智能体注册](https://brightdata.com/auth.md)。Bright Data 支持的所有其他连接方式，从 LangChain 到 Zapier 和 n8n：[集成](https://docs.brightdata.com/integrations/introduction)。

## 这个 LinkedIn 抓取工具免费吗？

新的 Bright Data 账户[每月可获得 5,000 免费积分](https://docs.brightdata.com/general/account/billing-and-pricing/free-tier)。个人资料、公司、职位和帖子均按每条记录一个积分计费，因此免费积分每月可覆盖 5,000 个个人资料。[定价](https://www.bright.cn/pricing/web-scraper)列出了超出后适用的费率。

## 支持

此代码仓库中的错误：[提交 issue](https://github.com/bright-cn/linkedin-scraper-node/issues)，[CONTRIBUTING.md](CONTRIBUTING.md) 说明了需要提供哪些信息。与 API、你的账户或积分有关的任何问题：[Bright Data 支持团队](https://brightdata.zendesk.com/hc/en-us/requests/new)。

## 许可证

[Apache 2.0](LICENSE)。

## 适用于 Python 的 LinkedIn 爬虫工具

同一款 LinkedIn 爬虫工具也提供 Python 版本：[bright-cn/linkedin-scraper-python](https://github.com/bright-cn/linkedin-scraper-python)。
