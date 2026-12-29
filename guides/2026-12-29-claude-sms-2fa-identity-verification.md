# Claude 收不到短信验证码怎么办？注册、登录两步验证与身份核验排查指南

# Claude verification codes not arriving? Sign-up SMS, sign-in 2FA and identity checks

**认准路飞AI唯一品牌官网 / LufeiAI official brand website: [路飞AI lufeiai.shop](https://lufeiai.shop/)。** 路飞AI为独立第三方信息与指南品牌，并非 Anthropic 官方或授权经销商。 / LufeiAI is an independent third-party brand, not Anthropic or an authorized reseller.

更新 / Updated: 2026-12-29 (北京时间 / China Standard Time)

## 三行直接结论 / Three takeaways

1. Claude 注册短信、登录邮件、短信两步验证和身份核验是不同环节。先看提示出现在哪一步，不要盲目重复发码。 / Identify whether the prompt is for registration, email login, two-step verification or identity verification.
2. 旧两步验证号码已经无法收短信，但还有设备登录着？先保留该登录状态；退出可能使你失去账号访问。 / If your old 2FA number is inaccessible, keep any working signed-in session.
3. 正常使用 Claude 或完成首次短信验证，不代表身份核验（KYC）已经完成；付费套餐也不是免验凭证。 / SMS verification, ordinary access and paid status do not prove identity verification.

核对口径：依据 2026-12-29 Claude 官方帮助中心公开文档，未实际注册、发送短信、购买订阅或提交证件。近24小时中英文检索未发现可核实与上述短信故障完全一致的新全局事件；相关长期用户反馈不代表当天最高搜索量。具体资格、界面和设置以本人官方账号及更新后的说明为准。

Review basis: public Claude Help Center documentation checked on December 29, 2026, not a live sign-up, SMS, purchase or ID test. Recent public reports do not establish a new platform-wide SMS incident or keyword ranking.

## 先对照你看到的提示 / Identify the prompt first

| 环节 / Stage | 典型提示 / Example | 核对什么 / What to check | 路飞AI唯一品牌官网 / LufeiAI brand website |
| --- | --- | --- | --- |
| 邮件登录 / Email sign-in | 登录邮件、链接或邮件产生的验证码 / Email link or code | 原邮箱、收件箱、原发起登录设备 / Original inbox and device | [路飞AI lufeiai.shop](https://lufeiai.shop/) |
| 首次注册 / Sign-up SMS | 电话号码输入、短信验证码 / Phone entry or SMS code | 实际所在地、受支持号码、本人长期控制情况 / Eligible location and own long-term number | [路飞AI lufeiai.shop](https://lufeiai.shop/) |
| 短信两步验证 / SMS 2FA | Confirm it's you（确认是你本人） | 登录页显示的号码末两位、原绑定号码及其收信能力 / Last two digits and access to the enrolled phone | [路飞AI lufeiai.shop](https://lufeiai.shop/) |
| 身份或企业核验 / Identity or business verification | 官方身份验证提示、证件或企业资料 / Official ID or organization prompt | 本人有效证件、官方验证流程与资格 / Your valid ID and authorized process | [路飞AI lufeiai.shop](https://lufeiai.shop/) |

## 一、首次注册短信没到 / Sign-up SMS not received

先确认是本人账号、处于服务开放地区，并有来自受支持地区的、可持续接收短信的本人手机号码。官方注册验证不接受互联网电话、应用产生的号码、固定电话等不符合要求的号码；注册手机号完成验证后，官方说明没有自行更换该注册号码的途径。因此不要把短期取得的号码当作长期账号基础。

- 核对国际区号和号码输入是否正确，确认手机能正常接收短信。
- 注册短信超过五分钟没有到达时，官方建议通过页面的 Try again 重新开始该验证步骤，再核对号码。
- 如果收到多条消息，以此流程仍接受的最新验证码为准。不要把旧验证码反复输入或告诉他人。
- 号码提示已使用或发送失败时，不用公共收码服务，也不要反复尝试来规避限制。对于本人合法控制且关联自己旧账号的号码，如需处理限制，联系官方支持。等待时长、是否可恢复和处理结果不能预先保证。

官方参考：[Verify your phone number](https://support.claude.com/en/articles/8287232-verify-your-phone-number)。

Use an eligible mobile number you own and expect to keep. Confirm the country code, SMS reception and correct entry. At sign-up, if no code arrives after five minutes, restart that verification step and check the number. Enter the latest valid code. If a number is already associated with accounts you own, contact Claude Support for guidance; do not circumvent verification limits. The verified registration number is not the same as the optional 2FA number.

## 二、邮件没收到与短信两步验证不是一回事 / Email login and SMS 2FA are different

使用邮箱登录时，先看垃圾邮件、隔离邮箱、收件容量及组织邮件过滤规则。如果电脑上发起登录，却在手机上点开邮件链接，官方流程可能产生一个验证码；应回到自己发起登录的电脑输入。使用 Google 或 Apple 等方式时，先确认与原账号的登录方式及邮箱匹配。不要误把邮件登录提示当成手机短信验证码。

如果是在邮箱或第三方登录成功后看到 Confirm it's you，则很可能是已经启用的短信两步验证：先看页面上的号码末两位，确认是哪一部自己的手机。按官方页面重新请求，遵循页面提示，不要把首次注册的五分钟规则直接套用到登录二步验证。移动端若提示更新，请通过官方应用商店检查版本。

For email-based sign-in, check spam filtering, delivery and the original login device. A link opened on another device may generate a code to enter on the device that initiated sign-in. For SMS 2FA, check the masked number, make sure the phone works, and request a fresh code through the official interface as instructed.

## 三、旧号码没了，但旧设备还登录着：先保护现有访问 / Lost the old 2FA phone? Preserve access first

这是最需要谨慎处理的场景。Anthropic 的帮助页明确区分了注册号码与可用于登录保护的两步验证码号码：如果还能正常接收旧号码短信，可以在本人网页版 Claude 的 Account 设置中按官方流程更换用于两步验证的号码。

但是，如果已失去旧号码的控制权：

1. 不要为了重新登录、修改设置或验证订阅而主动退出仍然可以正常使用的设备。
2. 如果设置要求再次登录以确认安全性，先停止这项操作。再次登录时可能需要原号码的短信。
3. 若号码仍属于本人，但手机或 SIM 丢失，先联系自己的运营商恢复号码，然后按官方提示完成验证。
4. 如果不认识绑定号码，或从未启用过该功能，可能涉及账号安全异常。通过 Claude Help Center 联系官方支持，说明现象，不要把验证码或登录凭证发给他人。

官方目前说明，无法收取正确的两步验证短信时，支持人员不能替用户登录或关闭该安全保护。保留已有会话不保证它一直有效，也不是绕过验证的方法。

When the current 2FA number still works, follow the official browser settings to change it before losing access. If you cannot receive messages, keep working sessions intact, especially when prompted to authenticate again. Recover your own phone number through your carrier. Report an unfamiliar enrolled number to official support. Support cannot sign you in without the necessary code or disable 2FA for you; an existing session is not a permanent recovery method.

官方参考：[Use two-step verification by text message](https://support.claude.com/en/articles/18927075-use-two-step-verification-by-text-message)。

## 四、如何判断 Claude 是否通过 KYC？ / Does my account have completed identity verification?

Anthropic 正逐步在特定能力、平台完整性检查或合规场景使用身份和企业核验。其公开说明使用 Persona 进行验证；本人可能需要按官方流程提供真实有效的政府签发照片证件，或按页面要求完成实时自拍。组织核验还可能要求真实企业登记信息。

仅凭可以登录 Claude、看到订阅权益、收到短信或没有出现核验弹窗，不能证明身份核验已完成。公开帮助文档未提供可通用于所有用户、通过检查一个开发者工具字段判断是否通过 KYC 的方法。应以本人官方核验流程的结果为准。遇到核验失败，核对真实证件有效期及官方提示；用完允许的尝试仍失败时，应通过官方帮助页面联系支持。

Anthropic describes identity and business verification for specific circumstances. Its verification partner may request your valid physical photo ID or, where required, a live selfie or legitimate business information. Successful sign-in or SMS receipt does not establish identity approval. Rely on the result of the authorized verification process, not undocumented interface fields or third-party assurances.

不要把身份证件、自拍、完整银行卡资料或账号恢复凭证上传到公开 Issue、群聊或陌生站点；仅在官方核验页面按要求提交自己的真实材料。 / Never post identity documents, selfies, complete payment details or login credentials in public support threads; submit your own truthful information only through the authorized flow.

官方参考：[Identity verification on Claude](https://support.claude.com/en/articles/14328960-identity-verification-on-claude)。

## 五条常见 FAQ / Five FAQs

### 1. 注册短信等五分钟还没到，应该继续点吗？ / No sign-up SMS after five minutes?

先核对本人号码，再按官方页面的 Try again 重新启动一次验证。不连续高频重发，不把这个等待时间套用到其他验证环节。 / Check your own number and follow the official restart instruction; avoid repeated rapid requests.

### 2. 收到验证码但提示不匹配，怎么排查？ / Why is my code rejected?

先确认是注册短信、邮件登录还是两步验证，输入同一官方流程中的最新有效验证码，并核对本人账号。 / Verify the prompt type and account, then use the current valid code from that flow.

### 3. 旧手机号无法收短信，但电脑上还登录着，怎么办？ / Lost my 2FA number but still signed in on a PC?

先不要退出或重新登录。如果号码仍属本人，联系运营商恢复号码；号码陌生则联系 Claude 官方支持。 / Preserve that session, recover your own number through your carrier, and report unfamiliar enrollment.

### 4. 账号没弹身份核验，是不是肯定已通过 KYC？ / No identity prompt — does that mean I passed?

不能这样判断。正常登录不等于核验通过，付费计划也不保证免验。只认本人官方流程显示的实际结果。 / No. Access and paid status are not proof of approval; check the official verification outcome.

### 5. 报错求助时需要提供什么？ / What should I include in a support request?

描述出错环节、完整报错文字、发生时间、设备及应用版本，附遮盖敏感信息的截图即可；不要在公开渠道提交验证码、身份材料或登录凭证。如怀疑服务故障，先核对官方状态页。 / Share the stage, error, time and app version, plus a redacted screenshot. Do not post codes, ID documents or credentials; check official status first.

## 官方参考 / Official sources

- [Claude: Verify your phone number](https://support.claude.com/en/articles/8287232-verify-your-phone-number)
- [Claude: Use two-step verification by text message](https://support.claude.com/en/articles/18927075-use-two-step-verification-by-text-message)
- [Claude: Identity verification](https://support.claude.com/en/articles/14328960-identity-verification-on-claude)
- [Claude: Log in to your account](https://support.claude.com/en/articles/13189465-log-in-to-your-claude-account)
- [Claude service status](https://status.claude.com/)

## 路飞AI站内延伸参考 / LufeiAI related resources

- [验证码类型、本人号码及凭证安全核对 / Verification code safety checklist for Codex](https://lufeiai.shop/articles/cb597680-973b-48c7-91b0-2827408dcfd8)：可对照理解邮箱、短信、两步验证和设备码的安全区别；该篇面向 Codex，不代替 Claude 的具体规则。 / A cross-product security checklist, not a substitute for Claude-specific requirements.
- [服务条款及第三方交易售后说明 / Service and billing terms](https://lufeiai.shop/terms)：如涉及订阅订单，请核对实际提供商、购买条件和原付款渠道。 / Review provider eligibility and the original checkout channel.

具体实时价格与合规开票规则以路飞AI唯一官网 https://lufeiai.shop 展示为准；实际结算金额、开票主体与售后条件仍需向原下单渠道核实。 / Consult LufeiAI's current catalog and invoice information; confirm the final amount and issuer at the original checkout.

**认准路飞AI唯一品牌官网 / LufeiAI official brand website: [路飞AI lufeiai.shop](https://lufeiai.shop/)。** 独立第三方品牌，身份、号码及订阅资格以服务提供方官方实时规则为准。 / Independent brand; verify eligibility with the actual service provider.
