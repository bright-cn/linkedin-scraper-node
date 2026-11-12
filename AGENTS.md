# 供在此代码仓库中工作的编程智能体使用

更改任何内容前请先阅读本文。以下每一行均已于 2026-09-17 根据实时 API 或已安装的 SDK 进行验证。

## 此代码仓库可以演示的内容

LinkedIn 个人资料数据属于个人数据。API 本身也明确说明了这一点：个人资料数据集的 46 个字段中，有 8 个标记了 `pii: true`，即 `id`、`name`、`about`、`url`、`input_url`、`linkedin_id`、`first_name` 和 `last_name`。

- 示例使用职业信息已经公开的公众人物以及公司页面。请勿添加抓取普通个人的示例。
- 请勿添加基于 `discoverProfiles` 的示例。它按名字和姓氏搜索，属于人员搜索，而此代码仓库不会针对真实人物演示此功能。
- 客户须自行负责合规使用，README 会链接至 Bright Data 的合规资料，而不会在此复述。

## 身份验证

- SDK 首先从环境中读取 `apiKey`，然后读取 `BRIGHTDATA_API_TOKEN` 或 `BRIGHTDATA_API_KEY`，最后读取存储的凭据 `bdata login`。
- JavaScript SDK 不会读取 `.env` 文件。它没有 dotenv 依赖项，仅会读取 `process.env`。Node 20 可为它加载该文件：`node --env-file=.env`。
- 始终使用 `new bdclient({ autoCreateZones: false })` 创建客户端。若保持启用，SDK 会在首次请求时创建网络解锁器和 SERP 区域。此代码仓库从不使用区域，而没有付款方式的账户无法创建区域。
- 该类的 JSDoc 显示 `api_token` 和 `auto_create_zones`。这些是 Python 命名。此 SDK 验证所依据的模式使用 camelCase，snake_case 键会被静默丢弃。

## API 的行为方式

- 每次调用都是异步任务：触发、轮询、获取。预计耗时一到三分钟。这里没有值得使用的同步路径。
- LinkedIn 位于 `client.scrape.linkedin`。个人资料数据集为 `gd_l1viktl72bvl7bjuj0`，与控制面板中显示的 ID 相同。
- 执行采集调用时传入 `{ async: true, includeErrors: true }`。如果未设置，SDK 会省略 `include_errors`，而 API 默认关闭此选项，因此失效的个人资料会返回零行，看起来就像没有数据的个人资料。编排式辅助函数（`profiles`、`companies`、`jobs`、`posts`）无法传递此选项：`orchestrate()` 仅转发 `format` 和轮询选项。
- 轮询选项的单位是毫秒，而不是秒。`pollTimeout` 默认为 600000。
- 所有个人资料都会放入一个任务。API 按记录计费，而不是按任务计费；无论一个任务包含一个 URL 还是十个 URL，都需要一到三分钟。批处理是这里最显著的提速方式，也是 `scrape()` 接受列表的原因。
- 批次返回的行没有顺序保证，错误行会指出失败的输入。`attribute()` 会将返回行匹配回发起请求的 slug。切勿假设返回行顺序与输入顺序一致。
- 每条记录消耗一个额度。每月免费提供 5,000 个额度。
- `discoverProfiles` 接受 `{ first_name, last_name }`，而不是 URL。它执行名称搜索，zod 过滤器会直接拒绝 URL。
- `discoverJobs` 要求提供 `location`，还可选择提供 `keyword`、`company`、`time_range`、`job_type`、`experience_level` 和 `remote`。
- `limitPerInput` 是限制发现调用返回记录数、进而限制计费量的唯一参数。除非同时传入 `async: true`，否则它会被静默移除，因为选项模式是以 `async` 为键的联合类型，而同步分支会丢弃未知键。类型化的 `DiscoverOptions` 会提示你省略 `async`，因此看似正确的调用实际上没有上限。始终同时传入两者。问题跟踪见 [sdk-js#36](https://github.com/brightdata/sdk-js/issues/36)。
- 切勿在 README 中固定任务 URL。职位发布会关闭，导致每周实时检查变红，这并不是代码的问题。请按关键词和地点发现职位。
- 模式可能随时更改，恕不另行通知。切勿硬编码字段列表。使用 `client.datasets.linkedinProfiles.getMetadata()` 读取它。该方法返回 `{ id, fields }`，其中 `fields` 是以字段名称为键的对象，截至 2026-09-17 共有 46 个字段。SDK 自身的类型将 `fields: DatasetField[]` 声明为数组，这是错误的：将其作为数组迭代不会得到任何内容。问题跟踪见 [sdk-js#35](https://github.com/brightdata/sdk-js/issues/35)。
- 完整文档索引，每个条目对应一个 `.md` 页面：https://docs.brightdata.com/llms.txt

## API 会阶段性停滞

2026-09-16，在构建 Instagram 对应版本时，API 经历了多个约一小时的时段，大多数任务会一直停滞到轮询截止时间，并返回 `status: "timeout"`，且没有任何行。在这些时段之间，相同调用会在 62 秒到 200 秒内完成。负载并不能解释这一现象。

- 如果实时检查变红且唯一症状是超时，很可能正处于异常时段。先重新运行，再检查是否需要更改代码。
- `live.yml` 会在超时时重试一次，并将 README 矩阵限制为 `max-parallel: 3`。此限制并非修复方案，只是为了降低一次异常时段造成的影响。
- 不要为了追赶这种情况而提高 `POLL_TIMEOUT_MS`。停滞的快照即使等待 900 秒也没有完成。

## 在此开发

- `npm test` 可离线运行且不需要令牌。`npm run lint` 必须通过。
- CI 会在空白机器上使用 README 中的命令进行安装。每周工作流会针对真实 API 执行 README 中的每个围栏代码块，同一次运行还会执行规模较小的实时检查。
- README 中的字段表位于 `<!-- fields:start -->` 和 `<!-- fields:end -->` 之间，每周重新生成。请勿手动编辑。
- README 顶部的“最后验证”徽章行会由每周运行重写。请勿手动编辑。
- 保持精简：`src/` 中有 15 个文件和约 350 行 JavaScript。不要添加重试、去重、调度、数据库或并发功能。
