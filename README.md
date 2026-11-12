[![使用 LinkedIn 爬虫工具 API 抓取 LinkedIn 数据：个人资料、公司、职位和帖子。按 URL、名称和关键词采集或发现。免费开始使用。](.github/banner.png)](https://www.bright.cn/products/web-scraper/linkedin?utm_source=github&utm_medium=referral&utm_content=linkedin-scraper-node)

# 适用于 Node.js 和 JavaScript 的 LinkedIn 抓取工具

使用 Node.js 和 JavaScript 将 LinkedIn 个人资料、公司、职位和帖子抓取为 JSON。无需登录 LinkedIn，无需浏览器。基于 [Bright Data LinkedIn 爬虫工具 API](https://www.bright.cn/products/web-scraper/linkedin?utm_source=github&utm_medium=referral&utm_content=linkedin-scraper-node) 构建。新账户每月可获得 5,000 个免费额度。

[![实时检查](https://github.com/bright-cn/linkedin-scraper-node/actions/workflows/live.yml/badge.svg)](https://github.com/bright-cn/linkedin-scraper-node/actions/workflows/live.yml) [![最后验证](https://img.shields.io/badge/last%20verified-11%20Nov%202026-brightgreen)](https://github.com/bright-cn/linkedin-scraper-node/actions/workflows/live.yml) <!-- verified: rewritten by the weekly run -->

[快速开始](#如何使用-nodejs-抓取-linkedin-数据) · [无需登录](#无需登录即可抓取-linkedin) · [CLI](#批量-linkedin-个人资料爬虫-cli) · [端点](#抓取-linkedin-个人资料公司职位和帖子) · [数据](#linkedin-个人资料数据字段json) · [错误](#linkedin-爬虫错误) · [MCP 和 Claude Code](#linkedin-mcp-服务器和-claude-code-技能) · [免费额度](#这个-linkedin-爬虫工具免费吗) · [文档](https://docs.brightdata.com/products/scrapers/linkedin/introduction) · [支持](#支持)

使用 JavaScript 将 LinkedIn 个人资料、公司、职位和帖子转换为 JSON。无需登录 LinkedIn，无需浏览器。基于 [Bright Data LinkedIn 爬虫工具 API](https://www.bright.cn/products/web-scraper/linkedin?utm_source=github&utm_medium=referral&utm_content=linkedin-scraper-node) 构建。

使用 [Bright Data JavaScript SDK](https://github.com/bright-cn/sdk-js)。完整 API 文档：[LinkedIn 爬虫工具 API](https://docs.brightdata.com/products/scrapers/linkedin/introduction)。

此外还提供：用于个人资料的单命令 CLI，以及完全不需要 JavaScript 的 [Bright Data CLI](#linkedin-mcp-服务器和-claude-code-技能)。

LinkedIn 个人资料数据属于个人数据。请遵守适用于你的法律：[Bright Data 合规资料](https://www.bright.cn/legal-governance)。

## 如何使用 Node.js 抓取 LinkedIn 数据

需要 Node 20 或更高版本。此软件包使用 ESM，因此请使用 `import`，而不是 `require`。

```bash
npm install @brightdata/sdk
export BRIGHTDATA_API_TOKEN=YOUR_API_KEY
```

从 [Bright Data 控制面板](https://www.bright.cn/cp/setting/users)获取令牌。此 SDK 不会读取 `.env` 文件；Node 可通过 `node --env-file=.env yourscript.mjs` 为它加载该文件。

也可以不提供令牌。运行一次 `npx -p @brightdata/cli bdata login`：它会打开浏览器，从那以后，SDK 会自行找到存储的凭据，供你以及在该终端中工作的任何编程智能体使用。智能体无法点击完成登录，因此请先自行完成。

还没有账户？[创建账户](https://www.bright.cn/cp/start)；新账户[每月可获得 5,000 个免费额度](https://docs.brightdata.com/general/account/billing-and-pricing/free-tier)。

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

通常不到一分钟：API 会运行一个任务，`toResult` 会等待任务完成。每份个人资料消耗一个[额度](https://www.bright.cn/pricing/web-scraper)。

该代码片段中的三点并非可选。

`autoCreateZones: false` 会阻止 SDK 在启动时创建区域。这些区域供网络解锁器和 SERP 使用，它们是此爬虫从不接触的另外两款 Bright Data 产品。没有付款方式的账户无法创建区域。

`includeErrors: true` 会让 API 将失效的个人资料作为一行返回。否则，该行会被丢弃，你将得不到任何结果。

`async: true` 会让 `collectProfiles` 返回任务，而不是通过一分钟后就会放弃的同步端点。

`pollTimeout` 的单位是毫秒，而不是秒。从 Python 示例复制的数字会在首次状态检查前过期。

## 无需登录即可抓取 LinkedIn

LinkedIn 爬虫工具 API 不需要 LinkedIn 账户，也不需要登录 LinkedIn。唯一凭据是 Bright Data API 密钥，可将其设置为 `BRIGHTDATA_API_TOKEN` 或通过 `bdata login` 存储。

## 批量 LinkedIn 个人资料爬虫 CLI

此代码仓库中的命令会一次为多份个人资料运行 Node.js 快速入门，并写入一个 JSON 文件。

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

在终端中，`asking` 行会被以下内容原地替换，让你可以看到它正在运行以及已经运行了多久：

```
⠹ 2 profiles 0:01:12
```

```
--out PATH   output file, default linkedin.json
```

你请求的所有个人资料都会放入一个任务。API 按记录计费，而不是按任务计费；无论一个任务包含一个 URL 还是十个 URL，都需要一到三分钟，因此十份个人资料的等待时间与一份相同。

也可以导入它而不是直接运行，以便为每份个人资料获取 `ok` 和 `error`，而不是原始行。`scrape` 不会因为一份错误的个人资料而拒绝；请先检查 `ok`，再读取 `profile`：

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

该命令涵盖下表第一行。SDK 的其余 LinkedIn 功能对应其他各行，详见 [LinkedIn 爬虫工具 API 文档](https://docs.brightdata.com/products/scrapers/linkedin/introduction)。下面的每个代码片段都是完整的，只需要 `@brightdata/sdk`：可直接按原样粘贴。它们每周一都会在 Actions 中运行，每隔一天还会运行一次较小的检查，顶部徽章显示的是最新结果。

| 已有内容 | 所需内容 | 调用 |
| --- | --- | --- |
| 个人资料 URL | 该个人资料 | `collectProfiles([url], { async: true, includeErrors: true })` |
| 名字和姓氏 | 匹配的个人资料 | `discoverProfiles([{ first_name, last_name }], …)`，参见下方说明 |
| 公司 URL | 该公司 | `collectCompanies([url], { async: true, includeErrors: true })` |
| 职位 URL | 该职位发布 | `collectJobs([url], { async: true, includeErrors: true })` |
| 关键词和地点 | 匹配的职位发布 | `discoverJobs([{ location, keyword }], …)` |
| 帖子 URL | 该帖子 | `collectPosts([url], { async: true, includeErrors: true })` |
| 个人资料 URL | 该用户的帖子 | `discoverUserPosts([{ url }], …)` |
| 公司 URL | 该公司的帖子 | `discoverCompanyPosts([{ url }], …)` |

它们都挂载在 `client.scrape.linkedin` 下。

`discoverProfiles` 接受 `{ first_name, last_name }`，而不是 URL。它按姓名搜索人员。此 README 仅说明该功能存在，不会针对真实人物进行演示。

这里没有基于固定职位 URL 构建的示例。职位发布会关闭，而固定到该职位的代码片段会在关闭当周变红。请按照表中所示，改为按关键词和地点发现职位。

这些调用全都是异步任务。API 会触发任务，SDK 会进行轮询，调用会在准备就绪后返回。这就是调用需要一到三分钟的原因。API 的[同步端点](https://docs.brightdata.com/api-reference/scrapers/synchronous-requests)仅支持原始 HTTP，限制为 20 个 URL 和一分钟。

四个短名称 `profiles`、`companies`、`jobs` 和 `posts` 会在一次调用中触发、轮询和获取，并返回 `ScrapeResult`。`collect` 和 `discover` 这两个名称会返回需要你自行轮询的 `ScrapeJob`。只有第二组可以传入 `includeErrors`。必须区分失效个人资料和空个人资料的运行需要使用它。

### 在一个任务中抓取多份 LinkedIn 个人资料

URL 数组只会创建一个任务，而不是为每份个人资料各创建一个任务。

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

返回行没有顺序保证。请使用 `input_url` 将其与你请求的内容进行匹配，不要按位置匹配。

### 立即触发，稍后获取

对于超过几份个人资料的任务，不要阻塞进程一小时。触发任务，保留快照 ID，准备就绪后再获取。快照会保留 30 天供下载。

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

`ScrapeJob` 还提供 `download()`，用于将快照写入磁盘，以及用于停止任务的 `cancel()`。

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

职位发现按行计费，每行消耗一个额度，而宽泛的过滤器会匹配数千个职位发布。`limitPerInput` 可限制数量。上面的调用恰好返回了 5 条。

请同时传入 `async: true`。如果没有此键，该选项会在请求前被静默移除，且不会出现错误，任务将不设上限（[sdk-js#36](https://github.com/brightdata/sdk-js/issues/36)）。SDK 的 `DiscoverOptions` 类型要求省略 `async`，因此类型正确的调用反而会让你产生更多费用。

## LinkedIn 个人资料数据字段（JSON）

大多数人希望从个人资料中获取的字段：

```
name  position  city  current_company_name  followers  connections  experience
```

代码没有硬编码任何字段列表。API 返回的任何内容都会写入 `result.data`，以及命令生成的文件中。

API 在模式中使用 `pii: true` 将其中 8 个字段标记为个人数据：`id`、`name`、`about`、`url`、`input_url`、`linkedin_id`、`first_name` 和 `last_name`。请读取该标记，不要自行维护列表。

<!-- fields:start -->
<details>
<summary>全部 47 个字段及其类型和说明</summary>

每周通过 `client.datasets.linkedinProfiles.getMetadata()` 从数据集模式重新生成，因此不会过时。一份个人资料会包含适用于它的字段：示例文件包含这 47 个字段中的 32 个，另有模式未列出的 `timestamp` 和 `input`。

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `id` | 文本 | 个人数据。此人的 LinkedIn 个人资料唯一标识符 |
| `name` | 文本 | 个人数据。个人资料名称 |
| `city` | 文本 | 用户的地理位置 |
| `country_code` | 文本 | 用户的地理位置 |
| `position` | 文本 | 个人资料当前的职位或职务 |
| `about` | 文本 | 个人数据。简明的个人资料摘要。在某些情况下，网站仅显示以“…”结尾的截断版本，我们抓取的也是这个版本 |
| `posts` | 数组 | 包含与用户最近发布的 LinkedIn 帖子相关的信息，通常包括帖子标题、创建日期、帖子 URL 链接等。 |
| `groups` | 数组 | 该个人资料所属的 LinkedIn 群组 |
| `current_company` | 对象 | 提供用户当前职业职位的信息，通常包括公司名称、用户职务、公司 ID 以及公司所属行业或领域 |
| `experience` | 数组 | 包含用户职业经历的信息，通常包括用户职务、任职时长、公司地理位置、开始和结束日期、公司名称、公司个人资料 URL 链接等。 |
| `url` | URL | 个人数据。直接链接到 LinkedIn 个人资料的 URL |
| `people_also_viewed` | 数组 | 提供一份 LinkedIn 个人资料列表，查看过该用户个人资料的用户也查看了这些资料 |
| `educations_details` | 文本 | 提供用户教育背景的信息 |
| `education` | 数组 | 提供用户教育背景的信息，通常包括学位、开始和结束年份、专业领域等。 |
| `recommendations_count` | 数字 | 用户收到的推荐总数 |
| `avatar` | URL | 指向 LinkedIn 用户头像的 URL |
| `courses` | 数组 | 包含用户参加过的课程或教育项目的信息 |
| `languages` | 数组 | 包含用户不同语言熟练程度的信息 |
| `certifications` | 数组 | 执照与认证 |
| `recommendations` | 数组 | 用户从 LinkedIn 联系人或同事处收到的推荐 |
| `volunteer_experience` | 数组 | 包含与用户志愿工作相关的信息 |
| `followers` | 数字 | 关注该个人资料的用户/公司数量 |
| `connections` | 数字 | 该个人资料拥有的联系人数量 |
| `current_company_company_id` | 文本 | 个人资料最新/当前公司的 ID |
| `current_company_name` | 文本 | 个人资料最新/当前公司的名称 |
| `publications` | 数组 | 已发表的作品或演示文稿 |
| `patents` | 数组 | 已申请或获批的专利 |
| `projects` | 数组 | 职业或学术项目 |
| `organizations` | 数组 | 专业组织成员资格 |
| `location` | 文本 | 用户的地理位置 |
| `input_url` | URL | 个人数据。开始抓取流程时输入的 URL |
| `linkedin_id` | 文本 | 个人数据。LinkedIn 个人资料标识符 |
| `activity` | 数组 | 用户与帖子相关的任何活动 |
| `linkedin_num_id` | 文本 | 数字形式的 LinkedIn 个人资料 ID |
| `banner_image` | URL | 横幅图片 |
| `honors_and_awards` | 数组 | 获得的奖项与荣誉 |
| `similar_profiles` | 数组 | 与当前个人资料相似的个人资料 |
| `default_avatar` | 布尔值 | 头像是否为默认的空头像 |
| `memorialized_account` | 布尔值 | 表示账户是否已被设为纪念账户的布尔值 |
| `bio_links` | 数组 | 添加到个人简介的外部链接 |
| `first_name` | 文本 | 个人数据。用户的名字 |
| `last_name` | 文本 | 个人数据。用户的姓氏 |
| `urn_id` | 文本 | LinkedIn 使用的统一资源名称（URN） |
| `urn` | 文本 | 统一资源名称 |
| `influencer` | 布尔值 | 个人资料是否被标记为影响力人士 |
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

完整文件包含一份具有所有字段的个人资料，位于 [examples/sample_output.json](examples/sample_output.json)。

</details>

## LinkedIn 爬虫错误

| 你看到的内容 | 含义 |
| --- | --- |
| `API token required but not found.` | 退出码 2，尚未发出任何请求。请设置令牌。 |
| `failed  slug: ...` | 退出码 1。不存在该个人资料，通常是 slug 中有拼写错误。 |
| `failed  slug: the API returned no row for this profile` | 退出码 1。任务返回的结果中没有对应输入的行。请重新运行。 |
| `failed  slug: Polling timed out after 605s for sd_...` | 退出码 1。请求在 600 秒后放弃。API 响应缓慢的时段会导致这种情况。请重新运行。 |

任何失败都会以状态码 1 退出，因此可安全地使用运行结果作为脚本的执行条件。

在 SDK 中，相同情况如下所示：

| 你看到的内容 | 含义 |
| --- | --- |
| `AuthenticationError: No API token found.` | 任何位置都没有令牌：选项、环境和 CLI 登录中均不存在。 |
| 状态为 401 的 `APIError` | 令牌已设置，但不正确。 |
| `result.success` 为 `false`，`result.status` 为 `"timeout"` | SDK 放弃了等待。请提高 `pollTimeout`（单位为毫秒），或重新运行。 |
| `result.data` 中包含 `error` 键的行 | 当你请求 `includeErrors` 时，API 针对其中一个输入给出的响应。其他行不受影响。 |
| 本应出现错误却返回零行 | 你没有传入 `includeErrors: true`，因此 API 丢弃了原本会说明错误的行。 |

## LinkedIn MCP 服务器和 Claude Code 技能

无需 JavaScript，也无需安装任何内容。粘贴这两行；第一行会打开一次浏览器，也可以在 SSH 和 CI 中使用 `bdata login --device`：

```bash
npx -p @brightdata/cli bdata login
npx -p @brightdata/cli bdata pipelines run gd_l1viktl72bvl7bjuj0 collect_by_url "https://www.linkedin.com/in/satyanadella/"
```

这是 CLI 0.4.0 的语法；旧的 `bdata pipelines linkedin_person_profile` 形式已在该版本中移除。`bdata pipelines search linkedin` 用于查找爬虫工具 ID。LinkedIn 对应的 ID 为 `gd_l1viktl72bvl7bjuj0`（个人资料）、`gd_l1vikfnt1wgvvqz95w`（公司）、`gd_lpfll7v5hcqtkxl6l`（职位）、`gd_lyy3tktm25m4avu764`（帖子）和 `gd_m8d03he47z8nwb5xc`（人员搜索），全部使用 `collect_by_url` 方法。`bdata pipelines info <id> collect_by_url` 会列出爬虫工具的输入字段。每个工具都接受 URL、输出 JSON，并且每条记录消耗一个额度。

`npx skills add brightdata/skills` 会让 Claude Code、Cursor 和 Codex 学会这些命令及相关文档，之后即可使用自然语言操作。完整指南：[适用于编程智能体的 Bright Data](https://docs.brightdata.com/quickstart-coding-agent)。

需要供托管助手使用且没有终端？[Bright Data MCP 服务器](https://github.com/bright-cn/brightdata-mcp#which-tool-to-use)的 `social` 组中提供 LinkedIn 工具，除非你明确请求，否则该组默认关闭：

    https://mcp.brightdata.com/mcp?token=YOUR_API_TOKEN&groups=social

智能体还可以自行开通账户，无需填写注册表单：[智能体注册](https://brightdata.com/auth.md)。Bright Data 连接的其他所有平台，从 LangChain 到 Zapier 和 n8n：[集成](https://docs.brightdata.com/integrations/introduction)。

## 这个 LinkedIn 爬虫工具免费吗？

新的 Bright Data 账户[每月可获得 5,000 个免费额度](https://docs.brightdata.com/general/account/billing-and-pricing/free-tier)。个人资料、公司、职位和帖子按记录计费，每条记录消耗一个额度，因此免费额度每月可抓取 5,000 份个人资料。后续费率请参阅[定价](https://www.bright.cn/pricing/web-scraper)。

## 支持

此代码仓库中的错误：[提交问题](https://github.com/bright-cn/linkedin-scraper-node/issues)，[CONTRIBUTING.md](CONTRIBUTING.md) 说明了应提供哪些信息。有关 API、你的账户或额度的任何问题：[Bright Data 支持团队](https://brightdata.zendesk.com/hc/en-us/requests/new)。

## 许可证

[Apache 2.0](LICENSE)。

## 适用于 Python 的 LinkedIn 爬虫工具

同一款 LinkedIn 爬虫也提供 Python 版本：[bright-cn/linkedin-scraper-python](https://github.com/bright-cn/linkedin-scraper-python)。

## 更多 Bright Data 开源爬虫工具

其他以相同方式构建并提供实时验证示例的 Node.js 爬虫：

- [适用于 Node.js 的 Facebook 爬虫工具](https://github.com/bright-cn/facebook-scraper-node)
- [适用于 Node.js 的 Instagram 爬虫工具](https://github.com/bright-cn/instagram-scraper-node)
- [适用于 Node.js 的 ChatGPT 爬虫工具](https://github.com/bright-cn/chatgpt-scraper-node)
