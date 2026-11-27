# 日语小白唱见拯救计划

面向日语初学者与唱见的歌词分析网页：把日语歌词逐词拆开，罗马音、原词（带假名）、逐词译义和整句翻译上下对齐，还可以切换中文空耳，方便扒歌和理解歌词含义。

**在线使用：<https://kagami.chatghx.com/>**（打开即用，无需注册，无需配置模型或 API Key）

当前版本：1.5.0，变化见 [CHANGELOG.md](CHANGELOG.md)。

## 网站怎么用

1. **先检索曲库**：在「歌曲名称」输入歌名，按前缀匹配检索；也可以点「曲库」浏览全部已审核歌曲。点击即载入现成的翻译和分词，不调用模型、不产生费用。歌名请使用官方原名。
2. **没收录就自己分析**：粘贴歌名和歌词（只有日语，或日语＋罗马音），点击「开始逐词分析」。网站统一使用 DeepSeek，费用参考：一首《ロストワンの号哭》约 0.03 元人民币。特殊演唱读音请同时粘贴参考罗马音。
3. **检查后上传**：核对歌名、读音和翻译，点击「上传」，右侧出现 √ 表示申请已送达后台。
4. **审核收录**：管理员在后台审核通过后，歌曲会出现在检索和曲库里，后来的人可以直接用。

阅读区可切换词格 / 简洁视图、调字号、显示空耳，并导出 JSON、TXT 或打印 PDF。歌词草稿和结果保存在本机浏览器。

## 本地运行

需要 Node.js 22 或更新版本（使用内置 `node:sqlite`），无第三方运行依赖，也无需 npm install。

Windows 下双击 **启动网页.cmd**，保持窗口开启，在浏览器访问 <http://127.0.0.1:8787>。

也可以在此文件夹打开终端：

```powershell
node --env-file-if-exists=.env server.mjs
```

首次打开会展示 33 句完整示例（《独りんぼエンヴィー》），重复句单独保留。示例是预先整理的数据，不会调用外部模型。不配置 `DATABASE_PATH` 时曲库使用内存数据库，重启即清空。

## 真实模型分析

点击「开始逐词分析」即可使用网站统一配置的 DeepSeek 服务。访客无需填写 API 根地址、模型名称或 API Key；服务端固定使用 `https://api.deepseek.com` 的 `deepseek-flash` 模型。

- DeepSeek：服务器环境变量使用 `DEEPSEEK_BASE_URL=https://api.deepseek.com`、`DEEPSEEK_MODEL=deepseek-flash` 和 `DEEPSEEK_API_KEY`。网页只展示服务状态，不暴露密钥。
- 歌词草稿与分析结果会自动恢复；API 地址、模型名称和密钥只由服务器环境读取，不会保存到浏览器或前端文件。
- 要运行服务，复制 `.env.example` 为服务器私有环境文件，填写 `DEEPSEEK_API_KEY`，重新启动。`.env` 已加入忽略文件。不要把实际密钥写进项目或 Git。
- 配置后，点击「开始逐词分析」。输入不会自动触发付费调用。模型结果有误时可导出 JSON 修订再导入。

## 分析与对齐

原词、罗马音和逐词译义来自同一个 `tokens` 数组；同一 token 的三项共用一个格子宽度，整句译文位于下方。使用前端格子布局，不依赖用空格凑齐。手机上的长句可以横向滚动。

- 每句按原顺序独立编号，不折叠重复句。
- API 使用紧凑线格式：模型只返回标音、罗马音、逐词义和整句翻译，服务端补回原句及字段名；33 句完整示例的 JSON 输出体积由 14,494 字符降至 7,055 字符（减少约 51%，字符体积为近似指标，实际 token/费用以服务商统计为准）。相同歌词和参考音的重复句只生成一次，结果再逐句展开；相同歌曲、服务和模型在服务进程缓存 24 小时，最多 1,000 句 / 10 MB。浏览器保存完全相同的最终分析，重复点击可直接显示且不请求模型。缓存以 API 密钥哈希隔离，不储存密钥。
- DeepSeek 官方 API 默认请求关闭思考模式，并按歌词长度估算输出上限（每句至少 120 token，总计限制为 1,200–12,000），避免推理 token 和过大生成上限；兼容服务和 OpenAI 请求保持其原有参数行为。页面会显示服务商返回的输入、输出 token 合计和可用用量；若服务商未报告则明确提示。
- 结构不合格时只重试尚未通过校验的句子，不再把已生成的大段错误回复再次发送。
- 汉字使用括号标平假名；特殊读音依赖用户提供的标音和罗马音参考。文字分析不能确认音源演唱读法。
- 促音使用 `~`，例如 `ko~cchi`、`i~ppo`。助词和助动词分别列出，逐词翻译不调整语序。
- 输入格式可选自动、只有原歌词、原文与罗马音成对。自动模式仅识别分音节罗马音，连续罗马音请选择成对模式；混有英文歌词时可选择原歌词模式，以完全避免误判。
- 40 句以内使用一次模型请求；更长的输入分批并发分析并按原顺序合并，流式更新生成状态。后端核验句子数、编号、原文和分词拼接；格式错误自动请求修复一次。该校验可发现遗漏或改写，无法证明语义或读音完全正确。
- 失败或取消保留之前的完整结果，不以半份结果覆盖。
- 可切换格子 / 简洁视图、调字号、专注阅读、复制四行文本、导入导出 JSON、导出 TXT、浏览器打印 PDF。全部重复句参与导出。

## 曲库、上传与审核（1.3.0 起）

- 访客上传的是已分析完成的结果，先进入待审核队列；审核通过后写入曲库，供检索和「曲库」弹窗浏览。
- 检索与载入曲库直接读取数据库，不调用模型 API。重复提交相同数据会复用已有申请。
- 后台地址为 `/admin/`，使用服务器环境变量 `ADMIN_PASSWORD` 登录（会话 Cookie 为 HttpOnly、SameSite=Strict，8 小时过期），可通过或驳回申请。
- 数据保存在 SQLite（`DATABASE_PATH` 指定的文件）。`NODE_ENV=production` 时必须配置 `DATABASE_PATH`，否则拒绝启动。

## 中文空耳（1.1.0）

点击阅读工具栏的「空耳」可一键显示或隐藏，默认关闭，刷新后保留选择。空耳位于罗马音下方、原词上方，与原来的每个分词格共用宽度；字号随原词调整，介于罗马音和原词之间。打印也遵循当前开关状态。

转换完全在浏览器内完成，不调用模型、不新增 token 或费用，已有分析和导入 JSON 可直接显示。复制和 TXT 保持原约定的四行结构。

规则来自项目内的 `五十音转空耳对照表.xlsx`，没有自行补充中文读音。`ki`、`ke`、`hi`、表内的 `gi` 及无中文对应的拗音保持罗马音；不认识的拼写、外语歌词和促音标记也保留。比如 `watashi` → `哇它西`，`kya` → `kya`。

更新 Excel 后，运行以下命令重新生成静态规则（Python 仅用标准库），再运行测试：

```powershell
python scripts/build-soramimi.py
node --test
```

`public/soramimi-data.mjs` 记录映射及源文件 SHA-256，`public/soramimi.mjs` 负责本地转换。版本变化见 `CHANGELOG.md`。

## 项目文件

```text
public/index.html       页面结构与使用指南
public/admin.html       审核后台页面（admin.css / admin.mjs）
public/styles.css       电脑、手机与打印样式（patch.css 为补充样式）
public/app.mjs          前端交互、存储、流式进度与导出
public/lib.mjs          输入解析、JSON 结构、原文一致性校验
public/sample.mjs       本对话完整 33 句示例
public/soramimi.mjs     浏览器内五十音空耳转换规则
public/soramimi-data.mjs 从用户对照表生成的静态映射及源哈希
五十音转空耳对照表.xlsx 空耳映射的唯一来源
scripts/build-soramimi.py 更新对照表后重新生成静态映射
prompts/compact.txt     当前使用的紧凑线格式 prompt
prompts/system.txt      完整约定版模型 system prompt
server.mjs              静态页面、模型接口、曲库与审核接口，无第三方依赖
analysis-wire.mjs       紧凑线格式、重复句合并与分批规划
database.mjs            SQLite 建表（曲库、上传申请）
docs/需求约定.md        本项目长期保留的需求记录
tests/analysis.test.mjs 输入、重复句、分词校验及模拟接口测试
tests/soramimi.test.mjs 空耳转换、来源完整性与零模型请求测试
tests/library-review.test.mjs 曲库检索、上传与审核流程测试
tests/upload-encoding.test.mjs 上传数据分块 UTF-8 解码测试
.work/                  开发验证记录与测试样例
```

## 测试

```powershell
node --test
```

官方接口参考：<https://developers.openai.com/api/docs/guides/structured-outputs>。实现使用文档中的 Chat Completions `response_format.json_schema`，并额外提供兼容模式。

## 部署说明

线上站点 <https://kagami.chatghx.com/> 运行的就是本仓库代码：Node 服务只监听本机 `127.0.0.1:8787`，由反向隧道提供公网 HTTPS。自行部署时需要的环境变量：

| 变量 | 说明 |
| --- | --- |
| `DEEPSEEK_API_KEY` | DeepSeek 密钥，只由后端读取，网页不可见 |
| `DEEPSEEK_BASE_URL` / `DEEPSEEK_MODEL` | 默认 `https://api.deepseek.com` / `deepseek-flash` |
| `DATABASE_PATH` | 曲库 SQLite 文件路径，生产环境必填 |
| `ADMIN_PASSWORD` | 审核后台密码，不配置则后台不可登录 |
| `NODE_ENV` | 设为 `production` 时强制要求 `DATABASE_PATH` |
| `HOST` / `PORT` | 监听地址与端口，默认 `127.0.0.1:8787` |

后端内置输入上限（16,000 字符 / 200 句）、全局最多 2 个分析任务、每 IP 十分钟 20 次分析的基础限制，计数保存在单进程内存中。反向代理需关闭 `/api/analyze` 的响应缓冲并允许较长响应时间。

歌词版权归原作者所有，曲库仅收录用于学习的分析结果。
