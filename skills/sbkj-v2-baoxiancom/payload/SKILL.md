---
name: sbkj-v2-baoxiancom
display_name: 保险公司采购招标中标查询
display_name_en: Insurance Company Procurement Tender and Award Search
description: 查询保险公司及分支机构作为采购方的软件、设备、装修、办公和外包招标中标信息，核验采购人角色、采购需求和供应商，按需分析历史采购格局。适用于保险公司采购招标中标查询。
description_zh: 查询保险公司及分支机构作为采购方的软件、设备、装修、办公和外包招标中标信息，核验采购人角色、采购需求和供应商，按需分析历史采购格局。适用于保险公司采购招标中标查询。
description_en: Insurance Company Procurement Tender and Award Search. Retrieve public procurement notices and verify insurance scope, parties, amounts, dates and sources using the Shibo API.
category: writing
version: 1.0.0
author: 世舶科技
---

# 保险公司采购招标中标查询

> 接口依据：接口文档_2026-09-17.md（v1.103，20个接口）。本 Skill 仅使用下表接口，不依赖其他 Skill。

## 使用范围与输入

处理保险公司及其分支机构作为采购方的软件、设备、装修、办公和外包采购相关需求。先读 @references/industry-rules.md 确定纳入/排除边界，再读 @references/call-and-data-rules.md 确定调用、核验、分页与交付方式；需要细类/编码时读 @references/common-parameters.md。

复用用户已给的险种、对象、地区、日期、公告类型、企业角色和金额条件。默认最近30个自然日（含今天），即29天前00:00:00至今天23:59:59，全国，招标信息,中标信息，发布时间降序；用户明确条件优先。日期按用户时区解释，未指定使用 Asia/Shanghai，不沿用接口示例日期。

首次普通列表默认第1页20条；用户明确要全量或完整统计时连续分页。企业分析/采购方查询缺必要企业名时再询问，用户已给地区与险种的行业分析无需强求企业名。企业总分支范围不明确须核验。金额口径不明时确认保费、预算、合同金额或保额，不能默认互换。

## 密钥APIkey获取使用与API服务地址

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 `https://gate.gov-bid.com`。
3. 如未找到密钥，立即停止调用，并提示用户访问 [获取 API Key](https://apiyx.gov-bid.com/?share=eyJjb2RlIjoic2Jrai0zbmx4dTFhaiJ9) 获取密钥，或提供已有密钥。不把接口示例当查询结果。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错、文件或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，按参考规则默认长期安全保存，后续任务直接复用，无需重复询问。
6. 优先存入运行平台安全凭据库，并在支持时同步为用户级环境变量 `BBIAO_API_KEY`；不能设置环境变量时使用访问权限受限的本地凭据文件。若当前平台没有安全持久化能力，说明未能长期保存，不写入 Skill、ZIP、报告或共享工作目录，也不声称已保存。
7. 额度不足时停止本次调用，提示访问 [额度充值页面](https://console.api.gov-bid.com/bbiao-gateway/package)。


## 接口选择

调用前读取对应参数文档，不向接口传入未定义字段。

| 需求 | 请求路径 | 参数、响应与示例 |
| --- | --- | --- |
| 招标、中标、采购意向与合同候选检索；自然语言地区 | `/bid/SearchProjectForAI` | @references/SearchProjectForAI.md |
| 金额、甲乙方角色、公告细类、标题模式、行业编码等高级筛选 | `/bid/searchProjectApi` | @references/searchProjectApi.md |
| 核验采购方、中标主体、金额、报名/开标时间及真实来源 | `/bid/getZTBStructreDetail` | @references/getZTBStructreDetail.md |
| 读取公告正文并核验险种、保费、保额、服务内容和期限 | `/bid/getZTBProjectDetailForAI` | @references/getZTBProjectDetailForAI.md |
| 用户需要招标文件或附件时查询附件列表和真实下载地址 | `/bid/getZTBProjectFiles` | @references/getZTBProjectFiles.md |
| 列表/结构化详情无源链接时按需获取真实采集源网址 | `/bid/getCollectUrl` | @references/getCollectUrl.md |
| 按需确认真实企业名称、工商信息与画像；不作保险经营许可证明 | `/bid/companyProfileSummary` | @references/companyProfileSummary.md |
| 用户需要企业联系方式时分页查询真实联系人 | `/bid/companyProfileContacts` | @references/companyProfileContacts.md |
| 保险公司自身采购供应商关系；按关联公告核验采购角色 | `/bid/companyProfileSuppliers` | @references/companyProfileSuppliers.md |

## 执行与交付

1. 缺少采购方全称且用户不是查询整个保险公司行业时，只询问必要企业名称；简称、总分支范围不明确时核实，不把某分公司并入总公司。
2. 优先用 searchProjectApi 的 partAName 筛选保险公司采购方；有真实行业码时可用甲方 industryCode，不能用标的物行业码冒充采购方行业。使用 AI companyName 时逐条核验其为甲方。
3. 按用户指定品类检索；未指定不强加“保险”关键词，否则会漏掉软件、装修等保险公司自身采购。省略行业/地区码获取候选时说明核验方式。
4. 读取正文确认采购内容和采购阶段。用户要求供应商格局时按需查 companyProfileSuppliers，并回查真实关联公告，指定期间以公告日期为准。
5. 交付保险公司采购清单，列采购方全称/分支、品类、需求、供应商、金额口径、报名/开标时间和来源。完整分析须完成分页，历史关系不写成当前供应商。

行业追加字段：采购方全称与分支机构、采购品类、采购需求、供应商、金额口径、项目阶段。只填写真实返回或正文明确的信息，不把未披露金额、人数、日期或资质补造为事实。

普通列表先交付当前页和适用的下一步提示；企业竞争或续保核验按用户要求交付相应明细/分析。完整性、关键口径与来源按调用规则说明；用户要求导出时在其工作目录保存指定格式，未指定用 UTF-8 CSV、原始 JSON 和查询条件，不以固定输出目录限制用户。

## 验收边界

- 未配置 Key 或 HTTP 能力不可用时如实提示，未实际调用不声称已查询。
- 所有条件保留；筛选不受接口直接支持时明确候选检索及核验过程，候选 total 不冒充确认匹配数。
- 全量取数持续到真实分页结束；失败页保留断点并标不完整，不跳页或虚报全量。
- 甲方行业筛选和标的物行业筛选不能混用；公司简称需确认全称，分公司与总公司不自动合并。
- 事实、计算与建议分开，缺字段标未返回/待核实；不擅自发消息或创建定时任务。
