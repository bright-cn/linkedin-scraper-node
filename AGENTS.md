# 供在此代码仓库中工作的编码智能体阅读

更改任何内容之前，请先阅读本文。以下每一行都已于 2026-09-17 根据实时 API 或已安装的 SDK 进行验证。

## 此代码仓库可以演示的内容

LinkedIn 个人资料数据属于个人数据。API 本身也明确指出：个人资料数据集的 46 个字段中，有 8 个标记为 `pii: true`，即 `id`、`name`、`about`、`url`、`input_url`、`linkedin_id`、`first_name` 和 `last_name`。

- 示例使用职业信息已经公开的公众人物以及公司页面。不要添加抓取私人个体的示例。
- 不要添加基于 `discoverProfiles` 构建的示例。它通过姓氏和名字进行人员搜索，而此代码仓库不会用真实人物演示该功能。
- 客户有责任确保使用方式合规，README 会链接到 Bright Data 的合规材料，而不会在此复述。

## 身份验证

- SDK 会依次读取环境中的 `apiKey`、`BRIGHTDATA_API_TOKEN` 或 `BRIGHTDATA_API_KEY`，然后读取已存储的凭据 `bdata login`。
- JavaScript SDK 不会读取 `.env` 文件。它没有 dotenv 依赖，仅会读取 `process.env`。Node 20 可以为其加载该文件：`node --env-file=.env`。
- 始终以 `new bdclient({ autoCreateZones: false })` 的方式构造客户端。如果保持启用状态，SDK 会在首次请求时创建网络解锁器和 SERP 区域。此代码仓库从不使用区域，而且没有付款方式的账户无法创建区域。
- 类的 JSDoc 中显示了 `api_token` 和 `auto_create_zones`。这些是 Python 中的名称。此 SDK 用于验证的架构采用 camelCase，而 snake_case 键会被静默丢弃。

## API 的行为方式

- 每次调用都是异步任务：触发、轮询、获取。预计需要一到三分钟。这里没有值得使用的同步路径。
- LinkedIn 位于 `client.scrape.linkedin`。个人资料数据集是 `gd_l1viktl72bvl7bjuj0`，与控制面板显示的 ID 相同。
- 在采集调用中传入 `{ async: true, includeErrors: true }`。如果未设置，SDK 会省略 `include_errors`，而 API 默认将其关闭，因此无效个人资料会返回零行，看起来就像没有数据的个人资料。编排辅助函数（`profiles`、`companies`、`jobs`、`posts`）无法传递该参数：`orchestrate()` 只会转发 `format` 和轮询选项。
- 轮询选项的单位是毫秒，而不是秒。`pollTimeout` 默认为 600000。
- 所有个人资料都会放入一个任务。API 按记录而非任务计费，而且无论一个任务包含一个 URL 还是十个 URL，都需要一到三分钟。批处理是这里最显著的提速方式，也是 `scrape()` 接受列表的原因。
- 批处理返回的行不保证顺序，错误行会指出失败的输入。`attribute()` 会将返回行与请求它们的 slug 对应起来。切勿假定返回行顺序与输入顺序一致。
- 每条记录一个积分。每月免费提供 5,000 积分。
- `discoverProfiles` 接受 `{ first_name, last_name }`，而不是 URL。它是姓名搜索，zod 过滤器会直接拒绝 URL。
- `discoverJobs` 必须提供 `location`，还可选择提供 `keyword`、`company`、`time_range`、`job_type`、`experience_level` 和 `remote`。
- `limitPerInput` 是 discover 调用返回记录数量及其计费量的唯一上限。除非同时传入 `async: true`，否则该参数会被静默移除，因为选项架构是以 `async` 为键的联合类型，而同步部分会丢弃未知键。带类型的 `DiscoverOptions` 会要求你省略 `async`，因此看似正确的调用反而不会设置上限。始终同时传入两者。跟踪记录见 [sdk-js#36](https://github.com/brightdata/sdk-js/issues/36)。
- 切勿在 README 中固定任务 URL。职位发布会关闭，导致每周实时检查在代码本身没有任何问题的情况下变红。请按关键词和地点发现职位。
- 架构可能在不通知的情况下更改。切勿硬编码字段列表。请使用 `client.datasets.linkedinProfiles.getMetadata()` 读取它。它会返回 `{ id, fields }`，而 `fields` 是以字段名称为键的对象，截至 2026-09-17 共有 46 个字段。SDK 自己的类型将 `fields: DatasetField[]` 声明为数组，这是错误的：将其作为数组迭代不会得到任何内容。跟踪记录见 [sdk-js#35](https://github.com/brightdata/sdk-js/issues/35)。
- 完整文档索引，每个条目对应一个 `.md` 页面：https://docs.brightdata.com/llms.txt

## API 会间歇性停滞

2026-09-16，在构建对应的 Instagram 版本时，API 经历了数次约一小时的时段，其中大多数任务会一直停滞到轮询截止，并返回没有任何行的 `status: "timeout"`。在这些时段之间，相同调用会在 62 秒到 200 秒内完成。负载并不能解释这一现象。

- 如果实时检查变红，且唯一症状是超时，那很可能是遇到了异常时段。请先重新运行，再检查是否需要更改代码。
- `live.yml` 会在超时后重试一次，并将 README 矩阵的上限设为 `max-parallel: 3`。该上限并非修复方案，只是为了限制一次异常时段造成的影响。
- 不要为了追赶这个问题而提高 `POLL_TIMEOUT_MS`。停滞的快照即使等到 900 秒也没有完成。

## 在此代码仓库中工作

- `npm test` 可离线运行，不需要令牌。`npm run lint` 必须通过。
- CI 会在空白机器上使用 README 自身的命令进行安装。每周工作流会针对真实 API 执行 README 中的每个围栏代码块，每日工作流则运行规模较小的实时检查。
- README 中的字段表位于 `<!-- fields:start -->` 和 `<!-- fields:end -->` 之间，并且每天重新生成。不要手动编辑。
- README 顶部的“上次验证”徽章行会由每日运行重写。不要手动编辑。
- 保持精简：`src/` 中有 15 个文件和约 350 行 JavaScript。不要添加重试、去重、调度、数据库或并发功能。
