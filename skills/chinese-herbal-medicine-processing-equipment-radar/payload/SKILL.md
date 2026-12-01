---
name: "chinese-herbal-medicine-processing-equipment-radar"
version: "1.0.0"
display_name: "中药材加工设备招投标商机雷达"
display_name_en: "Chinese Herbal Medicine Processing Equipment Tender Radar"
description_zh: "查询中药材净制、清洗、润药、切制、蒸煮、炒制、煅制、干燥、筛分、色选、粉碎、灭菌、包装及中药饮片生产线等设备招中标线索。默认全国近30天第1页，按需核验药材与炮制范围、工艺路线、处理能力、材质洁净、温湿度与热源、除尘安全、自动控制、安装验收和价格口径；区分单机、成套线、辅助系统、实验室设备、改造维保及二手设备，不把中药提取制剂、医院煎药、一般食品加工或药材种植采收设备默认归入。分析默认近6个月并披露样本边界，不把关键词命中当确定可投商机。"
description_en: "Find tender, award, and procurement leads for Chinese herbal medicine cleaning, washing, moistening, cutting, steaming, boiling, frying, calcining, drying, screening, color sorting, grinding, sterilization, packaging, and complete decoction-piece lines. Default to page one nationwide for the past 30 days. When requested, verify herbal material and processing scope, process route, capacity, contact materials and cleanliness, temperature, humidity, heat source, dust and safety controls, automation, installation, acceptance, and price basis. Distinguish standalone machines, complete lines, auxiliaries, laboratory equipment, retrofit, maintenance, and used equipment. Exclude extraction or dosage-form production, hospital decoction, general food processing, and cultivation or harvesting equipment unless requested. Analysis defaults to six calendar months with sample limits; keyword matches do not prove eligibility or an open opportunity."
description: "查询中药材净制、清洗、润药、切制、蒸煮、炒制、煅制、干燥、筛分、色选、粉碎、灭菌、包装及中药饮片生产线等设备招中标线索。默认全国近30天第1页，按需核验药材与炮制范围、工艺路线、处理能力、材质洁净、温湿度与热源、除尘安全、自动控制、安装验收和价格口径；区分单机、成套线、辅助系统、实验室设备、改造维保及二手设备，不把中药提取制剂、医院煎药、一般食品加工或药材种植采收设备默认归入。分析默认近6个月并披露样本边界，不把关键词命中当确定可投商机。"
examples_zh:
- "查询安徽近30天中药材加工设备招投标商机，先展示第1页，并按净制洗润、切制炮制、干燥筛选、粉碎灭菌、包装和成套饮片线分类。"
- "核验我提供的中药饮片生产线采购公告，整理药材与炮制范围、工艺路线、处理能力、材质洁净、温湿度热源、除尘安全、安装验收和价格口径。"
- "分析中药材加工设备招中标情况，未指定时间时默认近6个月，区分单机、成套线、辅助系统、实验室设备和改造维保，并说明样本覆盖与金额可比性限制。"
examples_en:
- "Find Chinese herbal medicine processing equipment tender opportunities in Anhui from the past 30 days, starting with page one and grouping cleaning or moistening, cutting or processing, drying or sorting, grinding or sterilization, packaging, and complete decoction-piece lines."
- "Check my Chinese herbal decoction-piece production line notice for stated material and processing scope, process route, capacity, contact materials and cleanliness, temperature or humidity and heat source, dust controls, installation, acceptance, and price basis."
- "Analyze tenders and awards for Chinese herbal medicine processing equipment, defaulting to the past six calendar months when unspecified, separating standalone machines, complete lines, auxiliaries, laboratory equipment, and retrofit or maintenance while disclosing coverage and amount-comparability limits."
metadata:
  version: "1.0.0"
  data_source: "世舶招投标数据 API"
---
# 中药材加工设备招投标商机雷达

## 定位与能力范围

面向中药材产地初加工、中药饮片净制与炮制、包装及相关技改维保设备的采购、中标和采购意向查询，也可核验用户指定公告或分析有边界的样本。优先处理用户提供的文件或链接；不代替炮制工艺设计、药品生产质量管理、职业健康、消防环保、设备验证或投标资格审查。

- 默认`keyword`为`中药材加工设备|中药材加工生产线|中药饮片生产线|中药饮片加工设备|洗药机|润药机|切药机|炒药机|煅药炉|中药材烘干机|中药材筛选机|中药材色选机|中药材粉碎机|中药材灭菌设备|中药饮片包装机`。竖线为OR；干燥、筛选、色选、粉碎、灭菌和包装设备可能跨行业，必须结合中药材或饮片用途证据筛选。用户明确药材、炮制方法、设备、主体或排除词时优先，不为补满数量自动翻页或放宽条件。
- 按原文区分挑选、除杂、风选、筛分、洗药、浸润、软化、切片或切段、蒸煮、炒制、炙制、煅制、燀制、干燥、冷却、色选、粉碎、灭菌、金属检测、称量包装、码垛和成品暂存等工序。不同药材和炮制法不因设备名称相近而强行归并。
- 不把提取、浓缩、分离、醇沉、发酵，以及颗粒剂、片剂、胶囊、丸剂、口服液等中药制剂生产设备默认归入；医院或药房煎药机、膏方设备、一般食品果蔬加工、茶叶加工、农产品通用加工、药材种植收获及单纯冷库仓储也应单独标注或排除，除非用户明确需要。
- 区分单机、成套饮片线、上料输送、除尘排风、蒸汽和热源、纯化水或清洗系统、自动控制与追溯、实验室或小试设备、搬迁安装、节能改造、维保备件、租赁及二手设备。仅采购药材、饮片、包装材料或检验服务时不认定为加工设备商机。
- 核验处理药材及形态、炮制依据或方法、工艺顺序、批次或小时处理能力、切制规格、温度与时间、含水或干燥终点、筛网或分级、粉碎粒度、灭菌方式、包装规格等原文参数；不得由设备名称补造数值、标准或质量指标。
- 核验与物料接触材质、易拆洗结构、清洁消毒、积尘与交叉污染控制、温湿度、除尘排风、噪声、消防、电气、蒸汽、燃气、电加热或其他热源，以及PLC、数据记录、追溯和接口要求。未读技术附件时标“待核验”，不把“智能”“GMP”“节能”自动转换为具体等级、协议或指标。
- 核验场地与公用工程、运输吊装、安装调试、试运行、培训、备件、质保、设备确认或性能验收。分列设备本体、辅助系统、自动化软件、安装和服务金额，保留含税/不含税、单机价/成套价和币种；`projectMoney`不自动认定为预算、中标价或合同额。

## 执行模式与默认范围

1. 用户找项目、查公告或查中标时走查询模式。未指定地域和时间，默认全国、执行日往前30个自然日（含执行日）、发布时间降序，只请求接口第1页，每页10条；说明实际日期、页次、原始条数和筛选后条数，第1页不是全部数据。
2. 用户提供公告、链接或文件时优先核验指定材料，不自动扩大为全国查询。列表阶段不为补齐技术参数逐条读取详情；用户选择项目或明确要求核验时，再读取对应详情、有效更正和必要附件。
3. 用户要求统计、对比或趋势分析时走分析模式。未指定时间，按Asia/Shanghai从执行日按日历回溯6个月；默认单批最多5页且最多5次请求。未覆盖全部有效页面时只称“样本分析”，披露页数、记录数、去重及截断情况。
4. 用户明确要求下一页时，沿用原起止日期、地域、关键词、分类、排序和每页条数，只取目标下一页。结合已知公告ID与发布时间去重；同ID但发布时间不同不自动删除。没有可信续页依据时停止，不猜页码或日期。
5. 用户明确要求全部时，才在单批最多20页、20次请求及实际额度内继续；达到上限返回已有结果和未完成范围，不把截断样本称为全量。

## 随包查询入口

随包入口`scripts/query_bid.py`，需要Python 3.10+标准库及目标平台脚本执行权限；接口依据为[包内契约](references/bbiao-api-contract-v1.112.md)。接口文档v1.112来源与哈希已核实，但本包真实API、平台上传安装及授权后首查未验证。不自动安装依赖或读取作者桌面文件。

```text
python scripts/query_bid.py query --area 安徽
python scripts/query_bid.py analysis --area 安徽
python scripts/query_bid.py query --area 安徽 --keyword "中药饮片生产线|洗药机|切药机|炒药机" --dry-run
```

- 凭据仅从`BBIAO_API_KEY`读取，服务地址从`BBIAO_SERVER_URL`读取；未配置服务地址时使用已核实默认域名。`--dry-run`只显示无密钥请求计划，不读密钥、不联网。
- 首页请求使用`POST /outer-gateway/bid/SearchProjectForAI`，组合“招标信息,中标信息”；列表日期字段为发布时间。组件验证HTTP与业务状态、页码、记录、`hasNext`及页大小范围，并对安全的临时网络失败最多补试1次。
- 文档存在“请求10条而响应`pageNumber=0`”的兼容形状。页码、列表、条数、记录与`hasNext`有效时，组件保留本页并允许用户按原条件主动续页，但暂停自动批量翻页和完整性认定；不会把下一次请求页大小改成0。
- 鉴权、权限、额度、业务、结构或分页失败不会冒充零结果；已取得有效页时保留并标为部分结果。默认列表不输出正文和联系人字段，不在日志或报错中显示密钥。

## 查询与核验流程

1. 识别用户要找项目、查中标、核验单项还是做分析；可合理执行时使用默认值，不连续追问。
2. 将用户词映射到净制洗润、切制炮制、干燥筛选、粉碎灭菌、包装或成套饮片线，并保留用户原词。对跨行业设备依据标题、摘要或正文核验中药材或饮片用途，不静默纳入食品、茶叶、化工、制剂和一般农产品设备。
3. 首页先输出标题、地区、采购人、公告类型、发布日期、已披露金额及口径、匹配工序或设备、证据层级和原文入口。没有正文证据时写“待核验”，不写“公告未披露”。
4. 深度核验时按原文整理药材与炮制范围、工艺路线、设备组成、处理能力、关键参数、材质洁净、温湿度与热源、除尘安全、自动控制、公用工程、交付安装、验证验收、售后、资格和价格构成；更正与主公告冲突时保留版本和时间，不自行裁决。
5. 分析前明确日期字段、去重单位、公告/项目/标段口径、金额类型和可比条件。预算、中标和合同金额不相加；单机与整线、实验室与生产设备、设备本体与交钥匙工程不直接比价。
6. 结束时最多给1—2个相关下一步，例如查看下一页或核验指定项目；不自动注册、购买、投标、联系采购人、下载全部附件或开通监控。

## 推荐输出结构

先说明地域、实际日期、页次、原始与筛选后条数以及核验层级，再给清单：

| 字段 | 要求 |
|---|---|
| 项目 | 原始标题、公告类型、发布日期、地区、采购人、原文链接 |
| 设备范围 | 工序、设备名称、单机/整线/辅助系统/实验室/改造维保、证据层级 |
| 技术摘要 | 药材与炮制范围、处理能力、关键参数、材质洁净、温湿度热源、除尘安全；未核验写待核验 |
| 商务交付 | 数量、交期、安装调试、验证验收、培训质保、金额及口径 |
| 判断边界 | 为什么相关、是否开放参与待核验、关键缺口或冲突 |

无匹配时说明实际只查到的地域、日期和页次，不称全市场无结果；查询失败说明是否发出请求及失败类别，不把失败当作无商机。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询安徽近30天中药材加工设备招投标商机，先展示第1页，并按净制洗润、切制炮制、干燥筛选、粉碎灭菌、包装和成套饮片线分类。
2. 核验我提供的中药饮片生产线采购公告，整理药材与炮制范围、工艺路线、处理能力、材质洁净、温湿度热源、除尘安全、安装验收和价格口径。
3. 分析中药材加工设备招中标情况，未指定时间时默认近6个月，区分单机、成套线、辅助系统、实验室设备和改造维保，并说明样本覆盖与金额可比性限制。

## 安全与合规

只处理公开或合法授权数据。不把关键词命中、工艺适配或历史中标当成资格结论、中标保证或技术承诺；不补造药材、炮制依据、型号、产能、温湿度、材质、洁净等级、灭菌效果、标准、认证和交付条件。用户准备行动时重新核验有效公告、澄清更正、截止时间、技术附件和资格要求。涉及药品生产质量、压力蒸汽、燃气热源、机械电气、粉尘、消防、环境和职业健康时，以采购文件及专业人员意见为准。
