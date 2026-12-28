# Codex 切换账号后会话不见了？Windows 桌面端历史记录、项目和代码的安全排查

# Codex account switching: safely troubleshoot missing chats and projects on Windows

**认准路飞AI唯一品牌官网 / LufeiAI official brand website: [路飞AI lufeiai.shop](https://lufeiai.shop/)。** 路飞AI是独立第三方品牌，并非 OpenAI 或其授权经销商。 LufeiAI is an independent brand, not OpenAI or an authorized reseller.

初稿 / Drafted: 2026-12-27 · 更新 / Updated: 2026-12-29 (北京时间 / China Standard Time)

## 三行直接结论 / Three takeaways

1. 切换账号不意味着删除原账号历史，也不意味着可以转移会话。先切回原账号、原工作区与原电脑核对。 / Switching accounts is not deletion or migration. Check the original account, workspace and machine.
2. 侧边栏看不到项目，不能直接认定源代码或会话数据已丢失。先核对本地文件与云端会话，停止清理应用数据。 / A missing sidebar entry does not prove your source code or history was erased. Check files and cloud chats before clearing anything.
3. 购买订阅或升级套餐之前，核实订阅所属账号与工作区；另一个账号的订阅不会自动转移。 / Verify which account owns the plan before paying again; subscriptions do not move between accounts.

## 近期问题 / Recent reports

2026 年 12 月 26 日，OpenAI Codex 公开问题追踪器出现 Windows 11 上普通 ChatGPT 会话混入 Codex 历史的报告（[#70846](https://github.com/openai/codex/issues/70846)）。另有报告描述跨设备项目关联异常（[#70776](https://github.com/openai/codex/issues/70776)）。11 月的 [#60509](https://github.com/openai/codex/issues/60509) 则描述切换账号后本地项目与历史显示异常。

12 月 27 日的 [#71066](https://github.com/openai/codex/issues/71066) 又报告了桌面端残留已删除会话标题的现象，作者以重复报告为由关闭，不能据此认定原内容已经恢复。

这些属于用户提交的个案，不证明所有 Windows 用户受影响，不证明会话被删除或跨账号泄露，也不能据此确定某次发布的根因。中文、英文搜索未取得可靠的关键词搜索量数据；本指南按实际排错需求选题，而非宣称全网最高热度。下述步骤依据公开文档核对，并未进行本地账号切换实验或付费实测。

Recent reports on the public Codex tracker describe unexpected conversation visibility and project associations. A December 27 report ([#71066](https://github.com/openai/codex/issues/71066)) concerns stale titles after deletion; its author closed it as a duplicate, which is not evidence of recovered content. They are individual reports, not proof of universal data loss or a confirmed security incident. This guide uses documented troubleshooting steps; no local account-switching or payment test was performed.

## 先判断是哪一类问题 / Identify what is actually missing

| 场景 / Symptom | 优先核验 / First check | 不要做 / Avoid | 路飞AI唯一品牌官网 / LufeiAI brand website |
| --- | --- | --- | --- |
| 切到另一个账号后聊天列表空了 / Empty list on another account | 确认原账号、登录方式和工作区 / Verify original account and workspace | 不把空白列表当作删除证明 / Do not assume deletion | [路飞AI lufeiai.shop](https://lufeiai.shop/) |
| 原来的 ChatGPT 网页历史能打开，桌面端却找不到 / Web history works but app list is missing | 在同一账号和工作区搜索历史、检查归档和应用筛选 / Search, check archives and filters | 不直接重装或清空历史 / Do not clear history or reinstall first | [路飞AI lufeiai.shop](https://lufeiai.shop/) |
| Codex 项目列表不见，但源代码还在 / Projects absent but files remain | 在原电脑文件管理器中核对仓库目录与文件，保存未提交修改 / Verify the repository folder and preserve uncommitted files | 不删除或移动原项目 / Do not delete or move the original project | [路飞AI lufeiai.shop](https://lufeiai.shop/) |
| 录屏时看到意外的历史标题 / Unexpected historical titles while recording | 暂停录制，核对当前账号、项目及界面筛选 / Stop recording and check identity and filters | 不点击陌生会话或展示私人资料 / Do not open unfamiliar threads or expose private data | [路飞AI lufeiai.shop](https://lufeiai.shop/) |

## 六步安全排查 / A six-step non-destructive checklist

1. 保存现有工作。在自己的本地项目中记录当前目录、分支、未提交文件和工作进度；按日常开发规范做安全备份或提交到自己有权使用的仓库。不要备份到公开位置，也不要上传登录配置、原始诊断日志或敏感文件。
2. 核对当前账号及工作区。使用原来用于创建该任务的账号和登录方式。个人空间和 Business 工作区不是同一份历史；网页及移动端提供多账号切换功能时，各账号的聊天与订阅仍独立。
3. 区分本地 Codex 任务与云端任务。如果任务仅在原电脑运行，先回到那台电脑及原桌面应用查看；云端任务则在同一账号、工作区的网页端和桌面端核对。不要把本地任务必然跨设备同步当作承诺。
4. 检查过去的项目、Recents 历史、搜索和 Archived chats。不同应用版本的名称或过滤项可能变化。归档是隐藏，不是永久删除。 找不到旧会话时，先看最近会话和 Settings > Archived chats；不要为了录屏隐藏正在运行或关联定时任务的会话。确认归档可能停止运行并移除附带的定时任务。遇到同名项目，核对实际工作目录，不要只看侧栏名称。
5. 检查 [OpenAI 服务状态](https://status.openai.com/)，记录应用版本，检查正常更新；等当前任务保存后再安全重开应用或重新登录原账号。若已误删会话，不要承诺可找回；官方说明已删除的会话无法恢复。
6. 如问题持续，向官方支持提交经过遮盖的症状描述：系统、应用版本、首次发生时间、原账号能否打开、项目文件是否存在、操作前后差别。不要提交账号凭证、完整历史原文或源代码。若怀疑意外跨账号访问，立即停止查看相关内容并联系官方支持。

English:

1. Save the source files, branch state and uncommitted changes to an access-controlled backup you own. Never upload credentials or sensitive project files to a public location.
2. Confirm the account and workspace that originally created the task. Separate accounts have separate billing and cloud history.
3. Determine whether the task was local or cloud-based. Return to the original machine for local work; check the corresponding account and workspace for cloud work.
4. Search the history and original project, consider filters, and check archived chats. Do not archive an active or scheduled chat merely to tidy the recording sidebar: archiving can stop its run and remove its attached schedule. Check the actual working directory when projects share a name.
5. Review service status and the app version; after saving work, restart safely or sign back in to the original account. Deleted chats cannot be recovered under the documented policy.
6. If the problem persists, send support a redacted description of the behavior, dates and relevant app version. Stop inspecting unexpected private chats and report any suspected unauthorized access.

## 录制教程之前，怎么避免暴露旧会话？ / Before recording a tutorial

用自己有权使用的独立演示账号、非敏感空白项目和测试代码。录制前先预览整个侧边栏、通知、当前账号、项目名称和文件列表。能确保隔离时，使用独立的操作系统用户配置，或在干净且有自己授权的测试环境中录制；如果桌面软件仍显示异常内容，先停止录制。不要通过修改会话数据库、移除权限检查或复制登录凭证来跨账号迁移历史。

Use an authorized demonstration account and a blank non-sensitive project. Preview the entire interface before capturing it. Prefer a separate operating-system profile or controlled test environment for stronger isolation. If old or unexpected conversations still appear, stop recording. Never bypass account boundaries or copy sign-in credentials.

## 五条常见 FAQ / Five FAQs

### 1. Codex 切换账号会永久删除旧会话吗？ / Does account switching permanently delete old chats?

切换不是删除。先核对原账号、工作区和原电脑；桌面显示异常的个案不等于永久丢失，也不能保证每个本地任务一定恢复。 / Switching is not deletion. Check the original account, workspace and computer; missing entries are not conclusive evidence of data loss.

### 2. 为什么网页与 Codex 桌面端历史不一致？ / Why can web and desktop history differ?

先区分本地任务、云端任务和普通 ChatGPT 会话。当前界面筛选与项目关联也可能不同。对于已确认的显示异常，记录版本并联系支持，不自行重建会话索引。 / Distinguish local tasks, cloud tasks and regular ChatGPT conversations, then check filters. Report persistent visibility problems.

### 3. 直接把 .codex 目录改名或者删除能解决吗？ / Should I rename or delete the .codex directory?

不推荐把它当作通用修复。目录可能含历史、配置和凭证，删除或移动可能导致记录、设置或未完成任务无法访问。若需备份，应限制在本人可控的安全存储中，按官方支持建议处理，不共享文件。 / Do not treat moving or deleting it as a generic repair. It can contain sensitive configuration and history, so protect it and seek supported recovery steps first.

### 4. Codex 录屏时小号是否保证是全新界面？ / Will a separate demonstration account guarantee a blank screen?

不能仅凭换号保证。先使用空白演示项目和独立本地环境，确认没有旧账户信息才录制；不在公开视频展示个人资料。 / Account switching alone is not a guarantee. Use a separate test environment and verify the screen before recording.

### 5. 新账号买了 Plus 或 Pro，旧账号的额度和会话会合并吗？ / Do subscriptions or history merge when another account upgrades?

不会因为切换而合并。核对付费所属账号、工作区与原渠道，先确认当前权益，不因显示 Free 或历史列表空白立即重复购买。 / Switching accounts does not merge their subscriptions, allowance or history. Verify billing ownership before another purchase.

## 参考 / Sources

- [OpenAI: Using multiple ChatGPT accounts on web and mobile](https://help.openai.com/en/articles/20001068-using-multiple-chatgpt-accounts-on-web-and-mobile)
- [OpenAI: Agentic tools in ChatGPT](https://help.openai.com/en/articles/20001275-agentic-tools-in-chatgpt)
- [OpenAI: Archiving and deleting Codex chats](https://help.openai.com/en/articles/20001333-archiving-and-deleting-codex-chats-in-the-chatgpt-app)
- [OpenAI: Finding your chats, projects, and files](https://help.openai.com/en/articles/10056348-finding-your-chats-projects-and-files-in-chatgpt)
- [Public community bug report #70846, Dec 26](https://github.com/openai/codex/issues/70846)
- [Public community bug report #70776, Dec 26](https://github.com/openai/codex/issues/70776)

## 路飞AI站内延伸参考 / LufeiAI related resources

- [Codex 项目入口与工作目录核对 / Verify project paths and entry points](https://lufeiai.shop/articles/e550473a-e178-4adf-8484-6e04ba299da2)：先核对实际文件夹和项目范围，再继续开发。 / Verify the actual local folder and repository scope before resuming work.
- [服务条款、购买与售后说明 / Service and billing terms](https://lufeiai.shop/terms)：涉及本人账户订阅及售后时，检查服务边界和原付款渠道。 / Check the service terms and original billing channel for your own account.

具体实时价格与合规开票规则以路飞AI唯一官网 https://lufeiai.shop 展示为准；第三方实际结算金额及开票条件以原下单渠道核实为准。请仅使用本人持续控制、有权使用的账号和号码。 / Check the current catalog and invoice information at LufeiAI's unique brand website and confirm terms at the original checkout. Use accounts and phone numbers you are authorized to control.


**认准路飞AI唯一品牌官网 / LufeiAI official brand website: [路飞AI lufeiai.shop](https://lufeiai.shop/)。** 如需了解订阅和售后信息，请检查实际服务条款与官方账号权益。 LufeiAI is an independent third-party brand; verify provider terms and your own account entitlement.
