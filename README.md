# AstrBot · Danbooru 图片搜索

用中文、日文或 Danbooru 英文标签搜图。遇到歧义时，插件会列出候选标签供你选择。也可以只查标签、找画师，或单独搜索漫画。

**AstrBot 4.26 至 4.x** · [安装与升级](#安装与升级) · [配置标签匹配](#配置标签匹配) · [命令速查](#命令速查) · [常见问题](#常见问题)

> **从 1.2.0 升级**　请在插件设置的「DanbooruSearchOnline API 搜索与画师参数」中填写独立的 API Key 和登记的 Client。原有的 Danbooru 用户名和密钥保持不变。只用英文标签搜图可以跳过这一步。

## 安装与升级

在 [AstrBot](https://github.com/AstrBotDevs/AstrBot) WebUI 的插件管理页使用下面的仓库地址安装。已安装的用户可直接更新插件。

```text
https://github.com/DarJeeRin/astrbot_plugin_danbooru
```

手动安装时，将插件解压至 `data/plugins/astrbot_plugin_danbooru/`，确保该目录下直接包含 `main.py`。在 AstrBot 所用的 Python 环境中进入插件目录，运行 `python -m pip install -r requirements.txt` 安装依赖，然后重载插件。

## 配置标签匹配

插件会访问两个服务，各自使用独立的凭证。

| 服务 | 用途 | WebUI 设置 |
| --- | --- | --- |
| DanbooruSearch | 中文和日文语义匹配、画师推荐 | 展开「DanbooruSearchOnline API 搜索与画师参数」填写 |
| Danbooru 图站 | 校验英文标签、检索图片 | 顶层的 Danbooru 用户名和 Danbooru API Key，可选、成对填写 |

[获取 DanbooruSearch API Key](https://sakizuki-danboorusearch.hf.space/developer/keys)

打开插件设置，在 `danbooru_search_online` 分组中填写下表各项。保存后重载插件。

发送 `/danbooru_tags 水手服` 查看标签候选，再用 `/danbooru_artists serafuku` 测试画师推荐。两条命令都无需下载图片。

| 设置项 | 填写方法 |
| --- | --- |
| 标签匹配与画师推荐密钥 `api_key` | 只粘贴 DanbooruSearch 签发的密钥，省略 `Bearer` 前缀。 |
| 登记的 Client 名称 `client` | 与登记名称完全一致，默认 `astrbot_plugin_danbooru`。 |
| 公开服务的 HTTPS Site `site` | 个人用途留空。公开业务填写登记的完整 HTTPS 地址。 |
| API 基础地址 `api_base_url` | 默认 `https://sakizuki-danboorusearch.hf.space/api`。密钥会发往此地址，只使用可信服务。 |

留空密钥会使用服务方的匿名共享额度。已填写的密钥被拒绝时，插件会提示检查登记信息，不会自动改用匿名请求。请勿在聊天中发送密钥，分享配置截图前请遮挡凭证。详见 [服务方 API 文档](https://sakizuki-danboorusearch.hf.space/api/docs)。

## 命令速查

| 示例 | 效果 |
| --- | --- |
| `/danbooru 水手服` | 先匹配官方标签，再随机搜图 |
| `/danbooru serafuku solo:150` | 同时包含两个标签，且图片评分至少为 150 |
| `/danbooru_tags 初音未来` | 列出语义候选，也可输入英文检查拼写 |
| `/danbooru_artists flat_color 1girl` | 仅推荐擅长这些标签的画师，不调用图站 API |
| `/danbooru_comic touhou:50` | 查找评分至少为 50 的东方系列漫画 |
| `/danbooru_r18` | 独立的成人内容命令，默认关闭 |
| `/danbooru_help` | 查看帮助，管理员可追加 `admin` 查看维护命令 |

**标签数量**　空格分隔的标签需要同时满足。默认最多使用 2 个普通标签，超出的会被忽略。漫画命令自带 `comic`，默认还可加 1 个标签。请按图站账号额度调整 `max_api_query_terms`，插件上限为 10。

**评分和评级**　最低分写在命令末尾，以英文冒号开头，默认 0。插件在下载前本地筛选，不接受直接输入 `score:`、`rating:` 或 `order:`。普通图片和漫画仅返回 General、Sensitive。开启 `enable_r18_search` 后，独立命令仅返回 Questionable、Explicit。请在平台侧设置适当的访问权限。

## 标签怎样匹配

搜图时优先展开手动别名。仍需语义匹配的中日文词会发往 DanbooruSearch 的 `/search`。默认置信度阈值为 0.78，领先差值为 0.05。结果不够明确时，复制候选中的英文标签重新搜索即可。画师推荐会把种子标签发往 `/artists`。

例如，管理员可以为常用词添加固定映射，之后直接用中文简称搜图。

```text
/danbooru_alias 葱娘 hatsune_miku
/danbooru 葱娘 solo
```

### 管理员命令

平台管理员和 `alias_admin_ids` 中的用户可以维护别名、调整搜索参数。

| 命令 | 用途 |
| --- | --- |
| `/danbooru_alias_list [关键词]` | 查看本地别名 |
| `/danbooru_alias_del 葱娘` | 删除指定别名 |
| `/danbooru_suggest_log 10` | 查看最近 10 条候选记录 |
| `/danbooru_api_params show` | 查看可调整的搜索与画师参数 |
| `/danbooru_api_params high_confidence_threshold=0.82 candidate_limit=6` | 保存参数并清除相关查询缓存 |
| `/danbooru_api_params reset` | 恢复搜索参数默认值，保留 API 地址、密钥、Client 和 Site |

连接和鉴权设置仅通过配置文件或 WebUI 管理。聊天命令不会展示这些值。手动别名和查询建议分别保存在 `data/danbooru/manual_aliases.json` 和 `data/danbooru/alias_suggestions.jsonl`。

<details>
<summary>常用设置和默认值</summary>

| 配置项 | 默认值 | 用途 |
| --- | --- | --- |
| `enable_chinese_lookup` | `true` | 启用中日文语义匹配 |
| `candidate_limit` | `8` | 歧义候选上限，可设 5～10 |
| `artist_limit` | `10` | 推荐画师数量上限 |
| `tag_cache_ttl_seconds` | `900` | 标签缓存时长，单位为秒 |
| `result_pool_size` | `100` | 随机选图的候选池大小 |
| `recent_history_size` | `200` | 每组查询记忆的近期图片数，0 关闭 |
| `max_file_size_mb` | `20` | 单张图片体积上限 |
| `user_cooldown_seconds` | `20` | 同一用户的搜图冷却时间 |
| `cache_hours` | `24` | 下载缓存保留时长 |

有剩余标签额度时使用 `random:N` 抽样，额度用满时改用历史 ID 游标随机取页。过滤后优先发送近期未出现的图片。完整设置见 [配置定义](./_conf_schema.json)。

</details>

## 常见问题

| 现象 | 建议 |
| --- | --- |
| 英文能搜，中文或画师推荐提示鉴权失败 | 核对 DanbooruSearch 密钥与 Client。公开服务还要检查 Site 是否完全一致。 |
| 第一次查询很慢 | [打开 Space](https://huggingface.co/spaces/SAkizuki/DanbooruSearch) 唤醒服务，稍后重试。默认读取超时 120 秒，临时错误额外重试 1 次。 |
| 图站返回 422 | 减少标签数量，检查账号额度和漫画命令的固定占位。 |
| 有标签却搜不到图片 | 降低最低分，减少组合标签，检查本地必含和排除项 `default_positive_tags`、`default_negative_tags`。 |
| 找到图片但发送失败 | 检查文件大小上限、图站 CDN 连通性和平台适配器的本地图片发送能力。 |

## 友情链接

<a href="https://huggingface.co/spaces/SAkizuki/DanbooruSearch"><img src="https://akizukipic.oss-cn-beijing.aliyuncs.com/img/file%20%281%29.svg" width="64" height="64" align="left" alt="DanbooruSearch LOGO"></a>

**[DanbooruSearch](https://huggingface.co/spaces/SAkizuki/DanbooruSearch)** · 作者 [凉宫秋月](https://github.com/SuzumiyaAkizuki)

基于语义匹配的 Danbooru 标签搜索引擎，支持多维匹配与共现关联推荐。

<br clear="left">

---

本插件为独立项目。图片版权归原作者或权利人所有，请遵守图站服务条款和所在平台的使用规则。
