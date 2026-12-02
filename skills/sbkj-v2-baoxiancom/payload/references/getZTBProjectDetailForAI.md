## POST 招中标信息详情（智能体、Agent专用）

**请求地址：** `https://gate.gov-bid.com/outer-gateway/bid/getZTBProjectDetailForAI?key=***`

**说明：** 根据项目 ID 和发布时间获取招中标项目信息正文详情，不包含结构化字段。

### 请求参数

| 参数名 | 类型 | 必填 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| id | integer | 是 | 337580128 | 项目ID |
| publishTime | string | 是 | 2026-07-06 18:11:40 | 项目发布时间，格式： yyyy-MM-dd 或 yyyy-MM-dd HH:mm:ss； |

### 请求示例

```json
{
  "id": 348824249,
  "publishTime": "2026-09-02 22:40:04"
}
```

### 响应参数

| 参数名 | 类型 | 说明 |
| --- | --- | --- |
| code | integer | 接口响应状态码 |
| msg | string | 解析响应信息 |
| subCode | string | 业务侧 code |
| subMsg | string | 业务侧 msg |
| data | object | 业务数据结果 |
| data.id | integer | 项目ID |
| data.newsTypeName | string | 项目信息类别ID（老版分类）：招标信息，中标信息，采购合同，采购意向，拍卖信息 |
| data.title | string | 项目信息标题 |
| data.content | string | 项目信息内容，已清除html标签（标讯信息正文内容） |
| data.proviceName | string | 项目信息省名称 |
| data.cityName | string | 项目信息市名称 |
| data.countyName | string | 项目信息区/县名称 |
| data.projectMoney | string | 项目金额 |
| data.projectClassName | string | 2025版14个项目子分类名称 |
| data.purchaseType | string | 采购类别名称 |
| data.partAIndustryName | array | 甲方行业，数组 |
| data.subMatIndustryName | array | 标的物行业，数组 |
| data.partAName | array | 甲方名称，数组 |
| data.partBName | array | 乙方名称，数组 |
| data.agentName | array | 代理机构名称，数组 |
| data.publishTime | string | 项目发布时间 格式：yyyy-MM-dd HH:mm:ss |
| returnValue | string | 单个值响应结果 |

### 响应示例

```json
{
  "data": {
    "id": 348824249,
    "newsTypeName": "招标信息",
    "title": "2026世界青年科学家峰会会务服务",
    "content": "2026世界青年科学家峰会会务服务 信息发布时间：2026-09-02 21:47:38 来源： 温州市 【字号 ⼤中⼩】 竞争性磋商公告 采购项目: 2026世界青年科学家峰会会务服务 公示编号: 330300261530010000005-GTWZ[2026]004 采购人: 名称：温州市科学技术协会 地址：温州市鹿城区市府路481号 联系人：陈雄 电话：0577-88962211 采购代理机构: 名称：宁波国际投资咨询有限公司 地址：温州市鹿城区市府路592号新益大厦13楼1302-B室 联系人：卢旭 电话：0577-8997588 采购组织类型: 分散采购 采购项目概况: 标段：1 标段名称：2026世界青年科学家峰会会务服务 数量：1 单位：项 预算金额：3700000 简要规格描述：具体详见磋商文件 供应商资格要求: 磋商文件的领取: 时间：2026-09-02 21:36 地址：浙江政府采购网（www.zcygov.cn） 方式：供应商登录政采云平台https://www.zcygov.cn/在线申请获取采购文件（进入'项目采购 响应文件的提交: 截止时间：2026-09-14 09:30 地址：浙江政府采购网（www.zcygov.cn） 同级政府采购监督管理部门: 名称：温州市财政局（浙江省政府采购行政裁决服务中心（温州）） 电话：0577-85501562 信息来源: 温州市 服务平台接收时间: 2026-09-02 21:47:38",
    "publishTime": "2026-09-02 22:40:04",
    "proviceName": "浙江省",
    "cityName": "温州市",
    "countyName": null,
    "projectMoney": "370万",
    "projectClassName": "竞争性磋商",
    "purchaseType": "服务类",
    "industryName": "技术推广服务,高等教育,国家行政机构",
    "partAIndustryName": [
      "技术推广服务",
      "高等教育",
      "国家行政机构"
    ],
    "subMatIndustryName": [
      "会议、展览及相关服务"
    ],
    "partAName": [
      "温州市科学技术协会"
    ],
    "partBName": [],
    "agentName": [
      "宁波国际投资咨询有限公司"
    ]
  },
  "state": 1,
  "msg": "ok",
  "count": 0,
  "returnValue": null,
  "returnvalue": null,
  "subCode": "0000000000",
  "subMsg": "成功"
}
```

---

