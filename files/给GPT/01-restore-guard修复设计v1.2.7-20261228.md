# 外部 Docker 试跑 · 阶段 B · **restore-guard 修复设计 v1.2.7**（按 GPT建议56 最小整改）· 2026-12-28

> **状态**：**v1.2.7 文档（仅文档；未改脚本、未执行、未复验、未创建 dummy、未注册/启动 SYSTEM 任务）**；取代 `…restore-guard-hash修复设计-v1.2.6-20261228.md`（v1.2.6 / v1.2.5 / v1.2.4 / v1.2.3 / v1.2.2 / v1.2.1 / v1.2 / v1.1 保留历史）。**本文件为完整正文**；对应 GPT56 最小整改 L-4（混合异常 canonical_status 优先级 + 状态层级区分）的修订稿；待 GPT 联合冻结复审 → 用户另行明确授权（先阶段 A 只读 R-1～R-4，再 D1 修复复验）后才实施。
> **依据**：`GPT建议56.docx`（24,690 B sha16 `80f7145d11a644c3` → `GPT建议56.txt` 208 行 / 5,130 字符 sha16 `b745be2adde51a73`）；`GPT建议55.docx`；`GPT建议54.docx`；`GPT建议53.docx`；`GPT建议52.docx`；`GPT建议51.docx`；`GPT建议50.docx`；`GPT建议49.docx`；`GPT建议48.docx`；`外部Docker试跑-阶段B-1a复核口径与开放阻断项-v1.1-20261227.md`（当前权威口径，保持不变）。
> **边界（不变）**：仅 dummy 规则（D1 类型）；不改 Public profile（E 未授权）；不建真实网络控制规则（D2 未授权）；不拉镜像（F）；不开代理/不做网络测试（G）；不 build/runtime/容器/模型/代码/commit/E 迁移；**不改 `EnableDockerAI`**；**旧 `restore_guard_result.json` FAIL 原样保留、不覆盖**。
> 记录：ZCode 主会话，2026-12-28。

## 〇、v1.2 → v1.2.1 修订任务书（GPT建议50 整改项：条款 / 修改理由 / 验收标准）

| 编号 | GPT50 整改项 | 修改理由 | 本稿位置 | 验收标准（v1.2.1 落实判定） |
|---|---|---|---|---|
| P0-1 | 修复 Canonical 序列化协议 | v1.2 同时规定「每条规则一行 + LF 行结束」与「S<len>:<utf8_bytes>」，字符串可含 LF 字节 → 按行拆分解析会把字符串内换行误当记录结束；排序定义混用 .NET Ordinal（UTF-16 代码单元）与 UTF-8 字节序 | §4.3 | **方案 A：完整字节流解析**（不按行拆分；按长度前缀逐字段解析；记录数量与结束位置由协议控制）；字符串内 LF/`\|` 均为数据；排序写死=规范化 token 编码为 UTF-8 字节序列后按无符号字节（0–255）逐字节字典序升序；补完整 token 语法（整数/长度/数量前导零、负数、`I0`/`I-0`、非法拼接）；不做隐式 Unicode NFC/NFD 规范化 |
| P0-2 | 补全 hash 定义 | v1.2 未定义计算哪些 hash、每个 hash 的准确输入范围、header/LF/记录边界/filter 状态/schema 版本是否纳入、sidecar 与 token 文件关联 | §4.6 | 明确 `base_hash`、`filter_hash`、`full_hash` 三者的输入字节流与组合规则；明确 header（含 schema 版本/store/count）、记录边界（LF 终结符）、filter 查询状态（含于 filter_hash）、末尾 LF 均纳入；JSON sidecar 与 token 流由同一份已采集验证规范化的内存数据结构生成（禁止各自重读系统对象） |
| P0-3 | 修复 expected_object 自哈希循环依赖 | v1.2 §6.1 把 `expected_object_sha256` 写进 expected_object.json 内部，再计算整个文件 SHA256 → 循环依赖，无法作为有效自校验值 | §6.1 | 改为**外部受保护完整性锚**：expected_object.json 内部**不含**自身 SHA256；SHA256 存于文件外受保护锚（受保护目录 ACL 文件/受保护任务参数/受限 ACL 元数据）；先建受保护目录并加固 ACL 再创建文件；普通用户不能同时替换锚与目标；SYSTEM 执行前重算文件 SHA256 与可信锚比较，不一致立即 FAIL；创建者/创建时间来自可信记录而非 JSON 自报；任务参数及安全描述符纳入信任链 |
| P0-4 | 完善 TOCTOU 风险处理 | 删除前重读≠原子验证并删除同一对象；重读后到删除命令执行前仍有竞态窗口 | §6.2 | 不宣称消除全部竞态；明确检查当前删除接口是否提供原子身份校验能力，不提供则记录剩余竞态风险；受控执行环境减少并发修改；删除后不仅查目标 GUID 消失，还重新检查 Group 完整对象集合、同名对象、同 GUID 对象及 InstanceID 变化；无法证明删除对象仍是预期对象→FAIL；不引入未经验证的复杂机制 |
| P0-5 | 补全 filter 发现与关联算法 | v1.2 列了七类查询对象与候选属性，但未定义完整可复现的发现/关联采集算法；R-1 与 R-3 可能两次独立采集不一致 | §4.4 | 枚举 NetSecurity 模块相关 filter 查询命令并记录实际参数/输入输出对象类型；明确每种 filter 与规则的关联查询方法；稳定身份字段及唯一性检查；逐规则×逐 filter 类型记录查询状态；发现全部相关 filter 类型与最终纳入 canonical 类型清单对照；R-1 与 R-3 共用同一采集结果与同一快照标识 |
| P0-6 | 补全 ACL 信任链 | 仅看 ACL 不能证明有效访问能力（继承/组/所有者/DeleteChild/上级目录替换/任务对象安全描述符）；Get-ScheduledTask/Export-ScheduledTask 不能单独证明普通用户无权修改任务 | §7 | 有效权限分析：父目录继承、用户组、所有者权限、目录级 DeleteChild、上级目录替换、任务对象 SD；任务对象安全描述符只读获取方式写死（Task Scheduler COM API `IRegisteredTask.GetSecurityDescriptor` 或等效只读 API/SDDL 读取；具体可用性 R-4 实测；不可用→NOT VERIFIED，不得以任务定义代替权限证明）；R-4 不出笼统 ACL PASS，按四部分+有效权限结论；任务参数及 SD 纳入信任链 |
| P0-7 | 明确最终 PASS 提交顺序 | v1.2 状态机 POSTCHECK→RESULT_VERIFIED→TASK_CLEANUP→PASS 未写清最终 PASS 结果 JSON 何时写入；若清理前写入，清理失败时文件已有"成功"结果 | §8 | 区分中间过程记录 / 临时验证结果 / 最终验收结果；最终 D1 PASS 只能在任务清理成功后提交；最终结果文件必须反映含任务清理在内的全部验收条件；最终结果文件写入失败→整体 acceptance 仍 FAIL/OPEN，不能靠其他日志宣布 PASS；任务清理失败→保留残留现场 + 人工处理另行授权 |
| 附-1 | 数组排序/整数语法（GPT50 R-2） | Ordinal 与 UTF-8 字节序不一致；未定义整数负数/前导零/`I-0` 等 | §4.3 | 按 UTF-8 字节无符号字典序；整数语法写死（非负、`I0` 唯一零、禁前导零、禁 `I-0`/`+`/负数、非法立即 FAIL）；长度/数量禁前导零（`0` 除外）；非法 token 拼接立即 FAIL |
| 附-2 | R-6 规则变化检测细化 | 仅比数量+GUID 集合会漏检 Action/Enabled/filter 变化 | §5 | 采集开始/结束比较完整规则及关联 filter 快照（完整 canonical 规范化结构）；报告写明两次快照无法绝对排除期间瞬时变化又恢复的检测边界 |
| 附-3 | R-1/R-3/R-4 任务书细节（历史修订来源=任务书 v1.1；当前执行版本=任务书 v1.3.1） | R-1 匹配键不能单字段模糊匹配、需记录命令/参数/错误、PolicyStoreSource 不可用须记录；R-3 多对多关联结构；R-4 当前不存在≠自注销 PASS、不得写测试 | §10、任务书 v1.3 | R-1 组合键（GUID+InstanceID+对象类型+来源）+ 四类差异 + 命令/参数/数量/错误原始记录；R-3 多对多结构 + 逐规则逐 filter 状态 + 前后快照一致；R-4 五项分别记录、无历史证据→NOT VERIFIED、静态权限分析与实际行为验证分开 |
| 附-4 | 共性：run-id 证据目录 / MANIFEST 自包含 / 统一状态 / 只读与证明边界 | 防跨轮覆盖；MANIFEST 自哈希循环；失败不能只在摘要；只读核验≠运行时安全证明 | §10、§12、任务书 v1.3 | 目录 `evidence-stageb/r1r4/<run-id>/{R1,R2,R3,R4,raw,reports,MANIFEST.sha256}`；MANIFEST 记录所有其他证据文件（自身不参与自身 SHA256）、另存 MANIFEST SHA256、记录最终归档 SHA256；统一状态枚举 PASS/FAIL/OPEN/NOT VERIFIED/NOT AUTHORIZED/NOT EXECUTED/QUERY_FAILED，未执行项不得排除出统计使整体显示 PASS；只读核验与运行时行为证明分开（设计风险/NOT VERIFIED 保留） |

## 〇-A、v1.2.1 → v1.2.2 补强清单（对应 GPT建议51；小范围文档补强）

| 编号 | 补强项 | GPT51 依据 | 本稿位置 |
|---|---|---|---|
| G-1 | 完整记录字段 schema、字段顺序/类型、数组嵌套解析规则；记录 LF 在字段解析完成后检查；严格 UTF-8/截断/数量不匹配/EOF 多余字节全失败；排序=完整规范化 token UTF-8 字节无符号比较（前缀短者在前、排序前不做未声明 Unicode 规范化、全文不以 .NET Ordinal 作排序依据） | §二 2.1 | §4.3 |
| G-2 | 三 hash 精确输入：schema 版本/store/count/记录终结符均纳入；算法/编码/大小写/换行/空集合表示固定；full_hash 组合格式无歧义；sidecar 与 canonical token 逐项对应；转换失败禁止输出看似完整的 canonical hash；`FQ:` 必须同时触发 baseline 不可用 | §二 2.2 | §4.6 |
| G-3 | 外部完整性锚独立性：具体位置/有权修改主体/普通用户能否经父目录继承或任务配置替换/SYSTEM 实际读取哪个锚/任务 Action·参数·脚本路径·任务 SD 均在信任链；父目录前置条件与创建时序（先验证父目录、显式 ACL、创建后复核 owner/ACL/重解析点，不能仅凭创建后 ACL 推断创建过程安全） | §二 2.3、§四 4.6 | §6.1 |
| G-4 | 删除接口实际能力核验清单：Get-NetFirewallRule 实际身份字段/Name GUID 格式/InstanceID 类型与唯一性/Remove-NetFirewallRule 实际参数集与删除语义/PolicyStore 范围/删后 Group 完整集合检查/同名·同 GUID·InstanceID 重建；不得凭设计假定 cmdlet 语义 | §二 2.4 | §6.2 |
| G-5 | filter 发现与 `SUCCESS_ABSENT` 可信前提（6 条）；字段分类（策略语义/系统内部身份/环境展示/方法或非数据成员/暂时无法分类）；无法分类→阻断 schema 冻结 | §三 3.3 | §4.4 |
| G-6 | ACL 有效权限边界：Allow/Deny ACE、继承标志与来源、用户及嵌套组 SID、所有者权限、相关系统特权、重解析点/路径重定向、任务引用文件 ACL；不得仅枚举 Access 列表；结论分三类（可证静态/无法确定/需运行时测试→NOT VERIFIED）；任务对象 SD、任务文件权限、相关注册表权限、Action 引用路径 ACL 分开记录 | §三 3.4、§四 4.3 | §7 |
| G-7 | D1 失败后 dummy 规则残留与清理责任：两类清理对象（临时 SYSTEM 任务 vs dummy 防火墙规则）分开；DUMMY_CREATED 后失败 dummy 可能残留；谁报告保管现场；后续清理另行授权；清理失败→acceptance 持续 OPEN；不得为清理任务误删 dummy 或扩大至真实规则 | §四 4.5 | §8 |
| G-8 | expected_object 创建时序先于 dummy 创建（10 步固定顺序） | §四 4.6 | §8 |
| G-9 | 最终 PASS 严格提交条件（8 条） | §四 4.7 | §8 |
| G-10 | 阶段 A 整体状态计算规则（全 P0 实际通过→可申请 D1 任务书；任一 OPEN/NOT VERIFIED→不得进入；任一 FAIL/QUERY_FAILED→阶段 A 未通过） | §六 6.2 | §12 |
| G-11 | R-1～R-4 任务书同步补强（历史修订=任务书 v1.2；当前执行版本=任务书 v1.3.1）→ 另附 `外部Docker试跑-阶段B-R1-R4只读核验任务书-v1.2-20261228.md`（snapshot 规则/MANIFEST 双排除/只读边界/R-1 组合键实测与歧义/R-2 每次采集前后快照配对与 schema 冻结顺序/R-3 SUCCESS_ABSENT 前提与字段分类/R-4 有效权限边界与历史日志边界） | §三、§四 | 另附 |

## 〇-B、v1.2.2 → v1.2.3 最小整改清单（对应 GPT建议52 §四/§六/§九）

| 编号 | 整改项（GPT52） | 优先级 | 本稿位置 | 验收标准 |
|---|---|---|---|---|
| H-1 | D-1 filter 对象属性 token 序列完整自定界 schema | P0 | §4.3 | `filter_projection_schema` 固定 schema_id/actual_type/instance_id/properties（property_name/value_type/canonical_token_type/fixed_order/null_semantics/array_semantics）；属性数量与顺序由冻结 schema 决定；不允许运行时按枚举顺序；每对象严格消费 N 个属性 token；`O\|`+type+instance_id+属性 token；`F<k>:`/`FA:`/`FQ:` 自定界 |
| H-2 | D-2 base_record 与 filter_record 两条 hash 输入流独立定义 | P0 | §4.3、§4.6 | `base_record` 只含基础五字段（base_hash 唯一输入）；`filter_record` 含 Name+InstanceID+七类 filter 投影（filter_hash 唯一输入）；逻辑完整记录不得直接作任一 hash 输入 |
| H-3 | D-4 expected_object / 任务配置验证 / 实际任务注册 / 任务 SD 核验时序接口 | P0 | §8 | 两阶段：阶段一（dummy 前）验证任务配置计划/脚本路径 SHA256/expected_object 与锚/预期任务名·身份·参数及可信来源；阶段二（任务注册后 SYSTEM 启动前）读实际任务核验 Action/参数/身份/任务 SD/引用文件与执行路径 ACL/与预定配置完全一致；阶段二通过（TASK_VERIFIED）才允许 SYSTEM 执行 |
| H-4 | D-3 Name/GUID 规范化算法固定 | P1 | §4.2 | GUID 固定格式表示 + invariant 小写转换（不依赖当前 Culture）；格式以本机实测冻结 |
| H-5 | D-5 D1 运行验收 vs MANIFEST/归档证据封存验收分开 | P1 | §8 | 运行验收=恢复动作/完整性/任务清理/最终结果写入与回读；证据封存=MANIFEST→伴随 hash→归档→归档外部交付记录；两层状态分别表达；封存失败不得宣布完整交付，但不要求运行结果文件提前含未产生归档 hash |
| H-6 | D-6 dummy 失败现场保管责任 vs 实际清理授权 | P1 | §8 | 操作者负责停止/报告/保留现场；删除 dummy 或清理任务须明确授权；未授权不得擅自清理；清理失败单独记录不覆盖原始失败 |
| H-7 | D-7 统一版本引用 | P1 | 全文 | §十/§十三/附-3/附-4 全部改 v1.2.3/任务书 v1.3；附-3/附-4 注明历史修订来源 |
| H-8 | snapshot_id 与 precheck/postcheck 快照 ID 关系 | P1 | §5、§10、任务书 v1.3 | `snapshot_id`=一次正式规范化采集；`precheck_snapshot_id`=采集前完整快照；`postcheck_snapshot_id`=采集后完整快照；三者不混用；R-1/R-3 共用同一实际采集结果与同一 snapshot_id；R-2 四次独立 snapshot |
| H-9 | MANIFEST 伴随 hash 文件与归档外部交付记录可信保存位置 | P1 | §10、§12、任务书 v1.3 | `MANIFEST.sha256` 与 `MANIFEST.sha256.sha256` 纳入最终归档（归档 hash 保护）；归档 SHA256 存归档外受保护交付记录 `C:\ProgramData\bench-pilot-guard\<run-id>\delivery_record.json` + 交付报告正文副本；不得仅写归档同目录无保护普通文本 |
| H-10 | 威胁模型边界 | P0 附注 | §6.1、§7 | 信任 SYSTEM/Administrators；防普通用户/低权限主体；不抵御已获管理员权限攻击者；任务参数/SD 实际可信性 D1 实测 |
| H-11 | SUCCESS_ABSENT 六项前提须有实际可追溯证据 + schema 冻结顺序 | P0 附注 | §4.4 | 逐项说明查询方法/覆盖范围/关联方式/对象完整性依据；不能只列六条给 PASS；顺序=发现全部类型→获取属性→分类→确定投影→冻结→重采生成 canonical→算 baseline；不得先用候选属性建 baseline |
| H-12 | 有效权限分析不是简单枚举 ACE | P0 附注 | §7 | 嵌套组/Deny ACE/所有者权限/特权综合效果需明确计算或核验方法；不能实现→NOT VERIFIED |

## 〇-C、v1.2.3 → v1.2.4 最小整改清单（对应 GPT建议53 §十一：P0-1～P0-6 + P1-1～P1-6）

| 编号 | 整改项（GPT53） | 优先级 | 本稿位置 | 验收标准 |
|---|---|---|---|---|
| J-1 | P0-1 expected_object 真实 InstanceID 生成时序 | P0 | §6.1、§8 | 两阶段身份记录：阶段一创建受保护 `expected_object_plan.json`（预期 GUID/Program/预期属性等，不含尚未生成的 InstanceID）+ 锚；dummy 创建后立即读实际 Name/InstanceID/类型/关键属性 → 生成最终 `expected_object.json` 绑定实际 InstanceID + 独立锚 `expected_object.sha256` → 回读验证 → 之后才允许注册任务；SYSTEM 执行前再核验最终对象/锚/任务参数/任务 SD；若证明 InstanceID 可预先指定须有真实 API/行为证据 |
| J-2 | P0-2 任务注册后可能在核验前自动触发 | P0 | §8、§9、任务书 | 注册时任务必须处于**禁用状态**或不会自动触发的明确注册方式；注册后不得因时间/登录/启动/事件/其他触发条件自动运行；状态机 `TASK_REGISTERED_INERT → TASK_VERIFIED → EXPLICIT_START_AUTHORIZED → GUARD_RUNNING`；只有 `TASK_VERIFIED=PASS` 后由授权操作者显式启动并记录时间/操作者/任务状态/结果；无法证明核验前不会自动运行 → 停止、不允许注册或启动 |
| J-3 | P0-3 §五 R-6 编号冲突 | P0 | §五、§九、§十 | §五 改称 **R-2**（四次用户/SYSTEM 交叉采集统一归入 R-2）；**R-6 仅指证据归档完整性复算** |
| J-4 | P0-4 name / name_lower 排序键统一 | P0 | §4.3、§4.6 | 唯一定义 `canonical_name_lower`（先按 §4.2 做 GUID 格式验证+小写规范化）；`base_record`/`filter_record` 均使用规范化后的 Name；两条输入流均按同一 `canonical_name_lower` 的 UTF-8 无符号字节序排序；重复 `canonical_name_lower` → FAIL |
| J-5 | P0-5 FQ/转换失败/解析失败的诊断 digest 与 baseline hash 区分 | P0 | §4.5、§4.6、任务书 | sidecar 增加 `hash_status`、`diagnostic_digest`、`baseline_eligible`、`baseline_block_reasons`；`FQ:` 可进诊断 token 流并计算诊断 digest；只要存在 `FQ:`，filter_hash 的 baseline 状态必须 `INVALID`/`NOT_ELIGIBLE`；不得把诊断 digest 写成可用 filter_hash；转换失败/解析失败不得提交完整 baseline |
| J-6 | P0-6 删除接口不能证明原子身份删除时的执行阻断条件 | P0 | §6.2、§9 | 若无法取得足以证明删除目标身份的接口语义或等效控制措施 → **D1 不得执行**；不能以报告披露风险替代目标身份安全前提；不能在事后通过删除后快照反向证明删除动作当时没有竞态 |
| J-7 | P1-1 actual_type ↔ schema_id 唯一映射 + 冻结 schema 清单摘要 | P1 | §4.3、§4.4 | 一个 schema_version 下 actual_type→schema_id 一对一映射；同一 actual_type 多 schema 时必须把 schema_id 编入对象 token；冻结 schema 清单及其 SHA-256 纳入每次 canonical 采集元数据；N 从冻结 schema 读取；schema 未冻结完全禁止正式 canonical 采集；运行时属性数量/类型不符 → FAIL/baseline 失效；属性缺失/额外/顺序变化/类型变化均 FAIL；parser 证明每对象 N 个属性 token 完整消费无遗留 |
| J-8 | P1-2 count 唯一含义 | P1 | §4.6 | count = 本次完整、成功枚举并通过身份检查的规则总数；任何对象读取失败/转换失败/规则遗漏 → 不得通过减少 count 生成局部 baseline（整体 FAIL/OPEN） |
| J-9 | P1-3 R-1/R-3 正式采集顺序 | P1 | §4.4、§10、任务书 | 发现全部 filter 类型→获取属性→分类→确定投影→冻结 schema+摘要→按冻结 schema 执行正式完整采集→R-1/R-3 共用这一份正式采集结果（不是早期探索性枚举结果）→R-2 再用冻结 schema 四次独立采集；每次采集记录 precheck/snapshot/postcheck |
| J-10 | P1-4 sidecar 增加 schema 摘要/状态字段 | P1 | §4.5 | sidecar 增加 `schema_manifest_sha256`、`canonical_status`/`baseline_eligible`、`hash_status`/`baseline_block_reasons`、生成程序版本；保存生成程序版本、schema 摘要与对应关系；token 流 SHA-256 不自动证明与 sidecar 逐项一致 |
| J-11 | P1-5 delivery_record 不进入其所记录的归档 | P1 | §8、任务书 | `delivery_record.json` 不得进入它所记录的那个归档、不得递归打包纳入归档；其路径/创建者/ACL/写入时间/回读校验单独留证 |
| J-12 | P1-6 全文版本引用检查 | P1 | 全文 | 当前执行引用统一为 v1.2.4 / 任务书 v1.3.1；旧版本仅作历史来源标注 |
| J-13 | 其他（GPT53 §五/§六/§七/§八/§九） | 附注 | 多处 | `store` 受限 ASCII 枚举（仅冻结标识，拒绝未知值）；变化检测边界同步进 R-2 结果模板；baseline 仅在 R-1～R-3 完整性与一致性验证通过后才可作 D1 比较基准；有效权限分析需实际计算/核验方法（嵌套组 SID 展开/Deny ACE/所有者权限/特权/证据来源；不能计算→NOT VERIFIED）；最终状态三维分开（运行验收/证据封存/整体交付）；任务书补「R-1～R-4 全部通过仅意味着阶段 A 具备申请 D1 正式任务书的条件，不构成 D1 执行授权」 |

## 〇-D、v1.2.4 → v1.2.5 最小整改清单（对应 GPT建议54 §六：P0-5-A/B/C + P1-4）

| 编号 | 整改项（GPT54） | 优先级 | 本稿位置 | 验收标准 |
|---|---|---|---|---|
| K-1 | P0-5-A 定义 `diagnostic_digest` 唯一输入字节流 | P0 | §4.6 | 诊断流 = `header_filter + Σ filter_record`（与 filter_hash 输入流相同）：header 固定 `fwcanon-v2.1-filter\|store=<store>\|count=<n>` + LF；按 `canonical_name_lower` UTF-8 无符号字节序排序；token（含 `FQ:`）编码同 §4.3；LF 终结；SHA-256 小写 hex；字段名只能是 `diagnostic_digest`，禁止写入 `filter_hash` |
| K-2 | P0-5-B 定义 FQ 时字段输出 | P0 | §4.6 | `filter_hash=null` + `hash_status.filter=INVALID`；`diagnostic_digest`=诊断流 SHA-256；`full_hash=null` + `hash_status.full=INVALID`；`baseline_eligible=false`；`baseline_block_reasons` 至少含 `FILTER_QUERY_FAILED`；`base_hash` 可保留 `VALID` |
| K-3 | P0-5-C 定义转换失败/解析失败时 hash 输出 | P0 | §4.6 | 不得生成完整 baseline hash；`base_hash`/`filter_hash`/`full_hash` 均为 `null`（`hash_status` 对应 `NOT_COMPUTED`/`INVALID`）；`diagnostic_digest=null`（仅当另有明确、完整、可解析的诊断输入定义时才可计算；否则只保留原始失败证据，不生成貌似完整的 digest）；`baseline_eligible=false`；`baseline_block_reasons` 至少含 `CONVERSION_FAILED`/`PARSE_FAILED` |
| K-4 | P1-4 状态枚举、缺失值约定与字段约束 | P1 | §4.5、§4.6 | `canonical_status` ∈ {`OK`,`FAIL`,`OPEN`}；`hash_status` 为对象 `{"base","filter","full"}` 各 ∈ {`VALID`,`INVALID`,`NOT_COMPUTED`}；`VALID` 时字段为小写 hex，`INVALID`/`NOT_COMPUTED` 时字段必须为 `null`（不得保留诊断值）；不可用/未计算 hash 字段写出键且值为 `null`（不省略）；`baseline_eligible=false` ⇒ `baseline_block_reasons` 非空；`true` ⇒ 空数组；`full_hash` 仅当 base 与 filter 均 `VALID` 才 `VALID` |
| K-5 | 执行层补充：D1 任务书须写清静默→显式启动操作方式 | 附注 | §8、§9 | D1 正式任务书明确 `TASK_REGISTERED_INERT → EXPLICIT_START_AUTHORIZED` 实际操作方式（如何保持静默、核验后如何显式启动、如何确保启用或启动不会让其他触发器抢先执行）；不得 D1 实施时临时决定 |

## 〇-E、v1.2.5 → v1.2.6 最小整改清单（对应 GPT建议55 §七：P0-5-C-1 + P1-4-1 + P1-4-2）

| 编号 | 整改项（GPT55） | 优先级 | 本稿位置 | 验收标准 |
|---|---|---|---|---|
| L-1 | P0-5-C-1 明确 `NOT_COMPUTED` 与 `INVALID` 的唯一判定条件 | P0 | §4.6 | `NOT_COMPUTED`=输入流尚未完整形成、未执行 hash 计算；`INVALID`=已尝试计算但输入流/校验/计算过程不符合协议；`VALID`=完整输入流通过全部校验、hash 成功生成；`full_hash` 同规则（base 或 filter 未计算→`NOT_COMPUTED`；已尝试但组合协议不符→`INVALID`；仅 base 与 filter 均 `VALID` 才 `VALID`） |
| L-2 | P1-4-1 固定 `canonical_status` 与 FQ/转换失败/解析失败映射 | P1 | §4.5、§4.6 | `FQ:`/`QUERY_FAILED` → `canonical_status=OPEN`；已确认转换失败/解析失败 → `FAIL`；完整采集且所有校验通过 → `OK`；不得由实现者临时选择 |
| L-3 | P1-4-2 正常成功时 `diagnostic_digest` 固定为 `null` | P1 | §4.5、§4.6 | 正常成功且无 `FQ:` → `diagnostic_digest=null`；只有存在 `FQ:` 且诊断流完整可解析时才计算诊断流 SHA-256 |

## 〇-F、v1.2.6 → v1.2.7 最小整改清单（对应 GPT建议56 §四：L-4 状态语义补充）

| 编号 | 整改项（GPT56） | 优先级 | 本稿位置 | 验收标准 |
|---|---|---|---|---|
| L-4 | 混合异常时 `canonical_status` 优先级与状态层级区分 | P0/P1 | §4.3、§4.4、§4.5、§4.6 | 优先级 **`FAIL` > `OPEN` > `OK`**：存在已确认转换失败/解析失败 → `canonical_status=FAIL`（优先，即使同时存在 `FQ:`）；无转换/解析失败但存在 `FQ:`/`QUERY_FAILED` → `OPEN`；全部完整通过 → `OK`；`canonical_status` 只表示 canonical 数据完整性状态，不代替阶段 A 任务验收状态（R-3 查询失败 → R-3 P0 不得计为 PASS）；§4.3 的「FQ: 存在 → 整体 FAIL/OPEN」改为精确表述 |

## 一、问题与缺陷（GPT48/49/50 确认，不变）

1. 1a 实际恢复动作成立；`restore_guard_result.json` FAIL 原样保留。
2. **P0 新缺陷**：旧脚本按固定 Group 批量删除组内全部规则，未校验唯一 dummy 身份 → **`精确规则身份删除保护 = NOT IMPLEMENTED / OPEN`**。
3. legacy hash：`legacy_hash_context_dependent = CONFIRMED`；`legacy_hash_difference_root_cause = NOT FULLY ISOLATED`。
4. `Get-NetFirewallRule` 默认只读 PersistentStore；661 条≠完整有效策略集（ActiveStore 另查）。
5. 五字段 hash 只覆盖基础元数据；关联 filter 未纳入，不构成完整策略完整性证明。

## 二、设计总则

- 所有步骤 **fail-closed**：任何预检不过、身份/字段不匹配、未知枚举、未知字段、读取失败、歧义、写入失败 → **FAIL + 停止**；**预检整体通过前不执行任何删除**；异常保留现场（不自动清理其他对象、不重试删除）。
- 仅 dummy 规则；**新 run-id**、**新证据目录**；旧 1a 证据与 FAIL 原样；只处理本轮创建对象；不改 Public profile / Docker AI 开关 / 不拉镜像 / 不开代理。
- 设计完整性 ≠ 实现安全性；文档写入 ≠ 设计能实现 ≠ 实际执行已证明。三层分开表述。

## 三、身份与命名

- run-id（本次修复复验示例）：`stageb-1a-fix-<YYYYMMDD-HHMMSS>-<4hex>`（唯一）。
- Group：`bench-pilot-fix-<run-id>`；计划任务名：`BenchPilot-FixGuard-<run-id>`；规则 DisplayName：`bench-pilot-dummy-<run-id>`。
- 创建时记录 `expected_object.json`（写入受保护证据目录，**不含自身 SHA256 字段**；外部受保护完整性锚见 §6.1）：规则 GUID `Name`、DisplayName、InstanceID、Program 路径、**Program 文件 sha256**、Direction/Action/Enabled/Profile 原始值、创建时间、run-id、group、task 名。
- 恢复程序按 **`Remove-NetFirewallRule -Name <expected GUID> -PolicyStore PersistentStore`** 精确删除（不得按 Group 批量删）。
- GUID 严格格式校验与大小写规范化（规范化后小写）；**GUID 表示格式以 R-1～R-4 真实环境实测结果冻结**，不假定所有返回对象表示一致；不合法→FAIL。

## 四、采集与规范化 v2.1（`firewall-canonical-v2.1`）

> v1.1 的 `firewall-canonical-v2` 未冻结；v1.2 补入 GPT49 要求；v1.2.1 按 GPT50 P0-1/P0-2/P0-5 封闭协议；v1.2.2 按 GPT51 补强；v1.2.3 按 GPT52 最小整改；v1.2.4 按 GPT53 最小整改；v1.2.5 按 GPT54 最小整改；v1.2.6 按 GPT55 最小整改；v1.2.7 按 GPT56 最小整改。正式定名 **`firewall-canonical-v2.1`**；schema 版本固定，字段变化必须升版本。

### 4.1 PolicyStore 与范围

- **主验对象 = `PersistentStore`**（本地创建/删除/恢复验证）；`ActiveStore` 作为额外只读对照（数量/集合/差异/策略来源），单独报告，不混入主 pass/fail；**不得因两 Store 有差异就自动修改/同步规则，也不得简单合并成一个恢复基线**。
- 每次采集有唯一 `snapshot_id`（同一次采集的所有 Store/上下文/filter 结果共用）；R-1 与 R-3 共用同一采集结果与同一 snapshot_id。

### 4.2 字段集与枚举实测冻结

- 纳入（基础元数据）：`Name`（GUID；**规范化算法固定（D-3）**：先按本机实测冻结的 GUID 表示格式（含/不含花括号、大小写以实测为准）解析为 GUID 值；canonical token 使用固定小写格式 `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`（无花括号、hex 小写、invariant 小写转换，**不使用依赖当前 Culture 的转换**）；规范化后出现重复名→FAIL）、`Direction`、`Action`、`Enabled`、`Profile`（位掩码）。**排除 `DisplayName`**（本地化文本，仅保留在审计 JSON/日志，不入 hash）。
- **正式枚举冻结步骤（阶段 A 执行时先做，只读）**：
  1. 只读读取实际对象类型（`Get-Member`、实际枚举定义检查成员）；
  2. 输出全部观察到的原始值及类型；
  3. 与设计映射表逐项比对（**同时验证枚举成员名称、实际类型和数值**，不只凭整数值）；
  4. 生成固定映射清单（`firewall-enum-map-v1`）及其 SHA256；
  5. 未知值/未预期枚举成员立即 **FAIL**。
- **映射规则（待验证设计映射；未完成实测冻结前不得宣称已通过；未知→FAIL，不得静默写整数/不得静默归默认）**：
  - `Direction`：`Inbound→1`、`Outbound→2`（本机 661 快照实测仅出现 1/2）；
  - `Action`：`Allow→2`、`Block→4`（快照实测仅 2/4）；
  - `Enabled`：**`Enabled/True→1`、`Disabled/False→0`**（快照原始值 1/2 为枚举底层，不得直转；映射须用语义判断）；`NotConfigured` 或其他未预期状态不得静默转换为 False → FAIL；
  - `Profile`：位掩码整数保留（实测 0–7；`Any=0`、`Domain=1`、`Private=2`、`Public=4` 及组合）；Any/组合/未知位按实测枚举成员核验；超出已知位→FAIL。
- R-1～R-4 执行前必须提供真实环境原始输出及冻结后的映射清单（作为阶段 A 采集的第一步产出）。

### 4.3 规范化序列化协议（P0-1；**方案 A：完整字节流解析**）

- **不再按行拆分记录**。文件是完整字节流：ASCII header + LF，后接**恰好 `count` 条规则记录**，每条记录以单个 LF 字节终结；最后一条记录 LF 之后必须 EOF（多余/缺失字节→FAIL）。LF 只作为**完整记录解析完成后的终结符**；字符串内部的 LF 是数据，不是记录分隔符。
- **Header**（仅 ASCII）：`fwcanon-v2.1|store=<PersistentStore|ActiveStore>|count=<n>` + LF；`<n>` 非负十进制、无前导零（`0` 除外）。Header 本身不含任意字符串，按第一个 LF 解析安全。
- **Token 语法（完整写死）**：
  - 字符串：`S<byte_len>:<utf8_bytes>`；`<byte_len>` 非负十进制、无前导零（`0` 除外）；先转 UTF-8 字节，按字节数写入长度；解析时**按字节数读取**（不得按 PowerShell 字符串 `.Length`）；严格 UTF-8 解码，非法编码→FAIL（**不静默替换**）。**初版不做隐式 Unicode NFC/NFD 规范化**，保留原始 Unicode 内容；仅对明确规定的字段做规范化（`Name` 按 §4.2 做 GUID 格式解析与 invariant 小写规范化，其余原始保留）。
  - `null`：`N:`；空字符串：`S0:`；`null` / 空数组 / 空字符串严格区分。
  - 整数：`I<decimal>`；**当前 schema 所有整数字段为非负**；`I0` 为唯一零表示；**禁止前导零**（`I00`、`I01` 非法）；禁止 `I-0`、`I+1`、负数；任何不符合语法→**立即 FAIL**。
  - 数组：`A<k>:`（`<k>` 非负十进制无前导零；`A0:` 为空数组；null 数组为 `N:`）；后接 **k 个完整类型化元素 token**（元素自身带类型前缀与长度/数量；token 边界由各自语法决定：`S<len>:` 固定字节数、`N:` 固定 2 字节、`I` 取连续数字、`A<k>:` 递归）；解析完 k 个元素后继续读下一个 `|` 字段分隔符或 LF 记录终结符。
    - 排序依据 = **将规范化后的元素 token 编码为 UTF-8 字节序列，按无符号字节（0–255）逐字节字典序升序比较**（**不使用 .NET StringComparer.Ordinal/UTF-16 代码单元比较**；全文不得以 `StringComparer.Ordinal` 作为排序实现依据）；比较的是完整规范化 token 的 UTF-8 编码；每字节按无符号值比较；**前缀相同时较短序列在前**；**排序前不得再做未声明的 Unicode 规范化**。
    - **不默认对所有 filter 数组去重**：只有确认某属性语义是集合、且元素顺序确无策略含义时才允许排序/去重；去重必须有**属性级依据**（列明允许去重的属性白名单及理由）；不确定→**保留重复项并排序**；sidecar 记录每个数组属性是否应用去重及去重前后计数。
    - 非法 token 拼接（缺分隔符、类型字母非法、长度与实际字节不符、未消费完元素等）→**立即 FAIL**。
  - 规则记录：`R|` + 固定顺序字段 token（`S<len>:<name>` | `I<direction>` | `I<action>` | `I<enabled>` | `I<profile>` | filter 投影 token…）；每条规则一行（LF 终结）；规则按 **`canonical_name_lower`** 的 **UTF-8 字节无符号字典序**排序；两规则 `canonical_name_lower` 相同→FAIL。
- **唯一排序键 `canonical_name_lower`（P0-4，GPT53）**：先按 §4.2 规则完成 GUID 格式验证与小写规范化；`base_record` 与 `filter_record` 均使用该规范化后的 Name；两条输入流均以同一个 `canonical_name_lower` 的 UTF-8 无符号字节序排序；重复 `canonical_name_lower` 直接 FAIL；文档中不再以 `name` / `name_lower` 两个名字混用排序键。
- **两种记录（D-2，GPT52）——base_record 与 filter_record 独立定义，禁止混用**：
  - `base_record`（**base_hash 唯一输入记录**）：`R|` + `S<len>:<name>` + `|` + `I<direction>` + `|` + `I<action>` + `|` + `I<enabled>` + `|` + `I<profile>` + LF（**只含基础五字段，不含 filter token**）。
  - `filter_record`（**filter_hash 唯一输入记录**）：`R|` + `S<len>:<name>` + `|` + `S<len>:<instance_id>` + `|` + 7 类 class token（固定顺序：Application、Address、Port、Service、Interface、InterfaceType、Security；各 class token 之间 `|` 分隔）+ LF（含基础身份字段 Name + InstanceID 与七类 filter 投影）。
  - **逻辑完整记录**（基础五字段 + 身份字段 + filter 投影的并集）仅用于人工审计/sidecar 说明，**不得直接作为 base_hash 或 filter_hash 输入**；两条 hash 输入流必须按上面各自定义从同一份规范化内存数据分别生成。
- **filter 对象属性投影 schema（D-1，GPT52；必须自定界）**：
  - `filter_projection_schema` 固定字段：`schema_id`（如 `firewall-filter-projection-v1`；**R-3 实测冻结前用 `-draft`，不得生成正式 baseline；schema 变化必须升级版本并改变 header**）、`actual_type`（该类 filter 实际 PowerShell 对象类型名，R-3 实测冻结）、`instance_id`（稳定身份字段，R-3 实测冻结）、`properties` 有序列表（每项：`property_name`、`value_type`（原始 .NET 类型）、`canonical_token_type`（S/N/I/A<k> 等）、`fixed_order`（从 0 起的固定序号）、`null_semantics`（null→`N:`；空字符串→`S0:`；空数组→`A0:`，严格区分）、`array_semantics`（元素 token 类型、排序、是否允许去重及属性级依据））。
  - **对象属性数量由冻结 schema 决定；属性顺序由冻结 schema 决定；不允许运行时按属性枚举顺序决定序列化顺序；每个 filter 对象必须严格消费完规定数量的属性 token**（多/少/类型不符/非法 token → FAIL）。
  - filter 对象 token 语法：`O|` + `S<len>:<actual_type>` + `|` + `S<len>:<instance_id>` + `|` + 按 schema 固定顺序的 N 个属性 token（token 间 `|` 分隔）；对象内部字符串/数组 token 由自身长度/数量自定界；解析完第 N 个属性 token 后，若该 class 还有下一个对象则必须读到 `|O|` 起始，否则读到 `|` + 下一 class token（或记录末尾 LF）；**不得依赖分隔符切分字符串数据**。
  - 7 类 class token（固定顺序）：`F<k>:` + k 个 filter 对象 token（对象间以 `|` 分隔）表示成功且有 k 个对象；`FA:` 表示成功且无关联；`FQ:` 表示查询失败（`FQ:` 存在 → baseline 不可用；canonical 数据状态按 §4.6 优先级：若同时存在已确认转换/解析失败 → `canonical_status=FAIL`，否则 → `OPEN`；阶段 A 任务验收层面 R-3 查询失败不得计为 P0 PASS）。
  - 候选属性清单（第一轮候选，**R-3 实测 + 字段分类后冻结为最终 schema**）：ApplicationFilter: Program、Package；AddressFilter: LocalAddress、RemoteAddress；PortFilter: LocalPort、RemotePort、Protocol；ServiceFilter: Service；InterfaceFilter: InterfaceAlias；InterfaceTypeFilter: InterfaceType；SecurityFilter: Authentication、Encryption、OverrideBlockRules、LocalUserOnly、RemoteUserOnly。
  - **schema 唯一映射与解析器验收（P1-1，GPT53）**：明确一个 `schema_version` 下 `actual_type → schema_id` 必须是一对一映射；若同一 `actual_type` 可能对应多个 schema，必须把 `schema_id` 编入对象 token；**冻结 schema 清单及其 SHA-256**，并纳入每次 canonical 采集元数据（`schema_manifest_sha256`）；每种对象类型的 N 从冻结 schema 读取；**schema 未冻结时完全禁止正式 canonical 采集**；运行时对象属性数量与冻结 schema 不一致 → FAIL/baseline 失效；属性缺失、额外、顺序变化、类型变化均 FAIL，不允许静默跳过；**parser 必须证明每个对象的 N 个属性 token 已完整消费且没有遗留 token**。
- **解析顺序（GPT50/51/52）**：记录字段数量、顺序、类型由 schema 固定；解析器必须**按字段 schema 与长度信息到达记录终点后，再验证下一个字节是否为 LF**（字符串内 LF 是数据、不是结构符号）；读取字符串 token 后下一 token 起始字节=长度前缀消费完毕后的下一字节；数组 `A<k>:` 递归解析 k 个完整 token 后继续读下一 `|` 或 LF；filter 对象按上述 N 属性 schema 严格消费；**不得依赖 `|` 分隔字符串数据**。
- **解析契约**：长度单位=UTF-8 字节；按字节数读取；**严格 UTF-8 解码**，非法 UTF-8 不替换（不得用替换字符或宽松解码继续生成 hash）；解析结束后必须**消费完整输入**（恰好 count 条记录 + 每条 LF + EOF）；非法长度前缀、长度不足、长度超出输入、token 截断、数组数量不匹配、记录数量不匹配、未知 token 类型、EOF 后多余字节、任何未解释尾随字节→**全部 FAIL**。
- 文件格式：UTF-8 无 BOM（header 与 token 均为 UTF-8 字节）；SHA-256 小写 hex；记录终结符 LF（1 字节 `0x0A`）在字节流解析中仅在完整记录解析完成后读取。

### 4.4 关联 filter 完整性（P0-5；发现与关联采集算法）

- **七类为第一轮候选范围，不宣称字段完整**：`ApplicationFilter`、`AddressFilter`、`PortFilter`、`ServiceFilter`、`InterfaceFilter`、`InterfaceTypeFilter`、`SecurityFilter`。提案属性（实施前按 `Get-Member` 实测补全并冻结）：ApplicationFilter: Program、Package；AddressFilter: LocalAddress、RemoteAddress；PortFilter: LocalPort、RemotePort、Protocol；ServiceFilter: Service；InterfaceFilter: InterfaceAlias；InterfaceTypeFilter: InterfaceType；SecurityFilter: Authentication、Encryption、OverrideBlockRules、LocalUserOnly、RemoteUserOnly。
- **完整可复现的发现/关联采集算法**（P0-5）：
  1. **枚举命令**：`Get-Command -Module NetSecurity` 筛选 `*Firewall*Filter*` 等相关命令，记录命令名、参数列表、输入/输出对象类型；记录每次实际使用的命令与参数；
  2. **关联查询方法**：对每类 filter 实测其与规则的关联方法（如 `-AssociatedNetFirewallRule` 或 filter 对象的规则关联字段），用 `Get-Member` 记录实际属性；记录稳定身份字段及其唯一性检查；
  3. **逐规则×逐 filter 类型查询状态**（不是仅每类整体统计）：`SUCCESS_PRESENT`（成功且有对象）/`SUCCESS_ABSENT`（成功且确实无关联）/`QUERY_FAILED`（异常/权限/读取失败）；**查询失败不得解释为空数组**；异常、权限不足、属性缺失→**FAIL**；
  4. **稳定标识关联**：规则 `InstanceID`/GUID + filter 对象实际类型 + filter 对象身份/InstanceID；不得仅靠 DisplayName；多对象按（实际类型名, InstanceID）UTF-8 字节序排序；**多对多结构**（不假设一规则一 filter 或一 filter 一规则）；
  5. **发现对照**：将枚举到的全部相关 filter 类型与最终纳入 canonical 的类型清单对照；若发现七类之外实际存在且影响策略语义的关联属性 → 必须纳入核验并报告；
  6. **未识别字段/属性 → FAIL**；记录每条规则每类 filter 的关联数量；
  7. **R-1 与 R-3 共用同一采集结果与同一 snapshot_id**，避免两次独立采集不一致；
  8. 采集前后完整快照一致性检查（§5）。
- **状态层级区分（GPT56）**：`QUERY_FAILED` 有两层含义，不可混用：①**Sidecar canonical 数据状态层**：按 §4.6 映射——无转换/解析失败时 `canonical_status=OPEN`（无法证明 filter 完整性）；②**阶段 A 任务验收状态层**：查询失败意味着 R-3 没有通过完整性核验，**R-3 P0 不得计为 PASS**（`OPEN` 不能替代 `PASS`，也不得把查询失败当空数组）。§4.4 中「异常/权限不足/属性缺失→FAIL」指任务验收/规范化结果不可作为有效通过，不改变 §4.6 的 `canonical_status` 优先级映射。
- **`SUCCESS_ABSENT` 可信前提（GPT50/51）**：要把 `SUCCESS_ABSENT` 作为可信状态，必须先证明：①查询方法在当前系统版本上确实适用；②查询范围覆盖目标 PolicyStore；③关联方法不会漏掉合法对象；④规则身份与 filter 身份的关联方式经过实测；⑤查询没有权限过滤或静默丢弃；⑥返回结果的对象类型和数量完整。以上前提未建立时，空结果只能说明「该查询没有返回对象」，**不能说明策略条件不存在**，状态记 `OPEN`/`NOT VERIFIED`（不得记 `SUCCESS_ABSENT`）。
- **字段分类（GPT50/51）**：对 `Get-Member` 返回的实际属性先分类：①策略语义字段 ②系统内部身份字段 ③环境/展示属性 ④方法或非数据成员 ⑤暂时无法分类的属性；不得把全部公开属性直接视为策略字段，也不得把未识别属性不加区分当作策略字段；**无法确认是否影响策略语义的字段 → 阻断 schema 冻结**。
- **`SUCCESS_ABSENT` 证据要求（GPT52）**：六项前提必须有**实际、可追溯的证据**（逐项说明查询方法、覆盖范围、关联方式和对象完整性依据），不能只在报告里列出六个条件就给 PASS；任一前提未建立 → 结果只能是 `OPEN`/`NOT VERIFIED`。
- **字段分类与 schema 冻结顺序（GPT52）**：必须按顺序：①发现所有相关 filter 类型 → ②获取实际属性 → ③分类属性的策略语义 → ④确定属性投影（`filter_projection_schema`）→ ⑤冻结 schema → ⑥重新采集并生成 canonical 数据 → ⑦才能计算可用 baseline。**不得先用七类候选属性生成正式 baseline，再补充发现其他类型**；旧 schema 下生成的结果作废或仅供发现分析。
- **实施前字段清单冻结**：先只读输出实际环境中每类 filter 的字段清单与关联关系，与候选清单逐项比对；确认后再冻结 canonical schema（`filter_projection_schema` 的 schema_id/actual_type/instance_id/properties 全部冻结并记 SHA256）。
- **R-1/R-3 正式采集顺序（P1-3，GPT53）**：①完成 filter 命令发现、属性读取和属性分类 → ②冻结 filter schema 及摘要（`schema_manifest_sha256`）→ ③按冻结 schema 执行正式完整采集 → ④R-1 与 R-3 共用这一份正式采集结果（**不是早期探索性枚举结果**）→ ⑤R-2 再使用已冻结 schema 执行四次独立身份采集；每次采集均记录自己的 `precheck_snapshot_id` / `snapshot_id` / `postcheck_snapshot_id`。
- 报告写明两层：基础元数据 hash + filter 投影 hash；**只有 filter 完整性通过后才不称「仅基础元数据摘要」**。

### 4.5 规范化 JSON sidecar

- 与 hash **同一份规范化数据结构、同一遍采集**生成机器可读 `canonical_<ctx>.json`（**禁止 sidecar 与 hash 各自重新读取系统对象**），至少含：
  - `schema_version`（`firewall-canonical-v2.1`）、`schema_manifest_sha256`（本次使用的冻结 schema 清单摘要）、`store`、`snapshot_id`、`count`、采集元数据（§5）、`generator_version`（采集/生成程序版本）；
  - `canonical_status`（枚举：`OK` / `FAIL` / `OPEN`；优先级 **`FAIL` > `OPEN` > `OK`**，映射固定见 §4.6：存在已确认转换失败/解析失败→`FAIL`（优先，即使同时存在 `FQ:`）；无转换/解析失败但存在 `FQ:`/`QUERY_FAILED`→`OPEN`；完整采集且所有校验通过→`OK`；仅表示 canonical 数据完整性状态，不代替阶段 A 任务验收状态）、`baseline_eligible`（bool）、`hash_status`（对象 `{"base": "VALID|INVALID|NOT_COMPUTED", "filter": "VALID|INVALID|NOT_COMPUTED", "full": "VALID|INVALID|NOT_COMPUTED"}`；三值判定规则见 §4.6）、`diagnostic_digest`（小写 hex 或 `null`；正常成功且无 `FQ:` 时固定为 `null`，仅 `FQ:` 且诊断流完整可解析时计算）、`baseline_block_reasons`（字符串数组；`baseline_eligible=false` 时必须非空且至少含一个原因码；`baseline_eligible=true` 时为空数组）；
  - **缺失值约定**：不可用/未计算的 hash 字段必须写出键且值为 `null`（**不得省略字段**）；`diagnostic_digest` 未计算时写 `null`；原因码示例：`FILTER_QUERY_FAILED`、`CONVERSION_FAILED`、`PARSE_FAILED`、`COLLECTION_INCOMPLETE`；
  - 每条规则：`source_object`（InstanceID、Name GUID、实际类型）、`raw`（原始读取值及原始类型）、`normalized`（规范化值）、`mapping_rule`（映射规则 id）、`conversion_failure_reason`（无失败为 null）、filter 关联标识列表、每类 filter 逐规则查询状态、数组去重标志与前后计数；
  - 任何转换失败逐条记录原因。
- sidecar 记录三个 hash 值（§4.6）、对应 token 流文件名及其 SHA-256、schema 摘要、生成程序版本与对应关系；**token 流文件的 SHA-256 不自动证明 token 流与 sidecar 逐项一致**——必须在生成阶段保证二者来自同一内存结构，并在最终证据中保存生成程序版本、schema 摘要和对应关系。

### 4.6 Hash 定义（P0-2）

| Hash | 准确输入（字节流） | 作用 |
|---|---|---|
| `base_hash` | `SHA-256( header_base + Σ base_record )`：header_base = ASCII `fwcanon-v2.1\|store=<store>\|count=<n>` + LF；每条 `base_record` = `R\|` + `S<len>:<name>` + `\|` + `I<direction>` + `\|` + `I<action>` + `\|` + `I<enabled>` + `\|` + `I<profile>` + LF（**只含基础五字段**）；规则按 `canonical_name_lower` 的 UTF-8 字节无符号字典序排序 | 验证基础规则元数据 |
| `filter_hash` | `SHA-256( header_filter + Σ filter_record )`：header_filter = ASCII `fwcanon-v2.1-filter\|store=<store>\|count=<n>` + LF；每条 `filter_record` = `R\|` + `S<len>:<name>` + `\|` + `S<len>:<instance_id>` + `\|` + 7 类 class token（固定顺序：Application、Address、Port、Service、Interface、InterfaceType、Security；每类 = `F<k>:`+k 个 filter 对象 token / `FA:` 成功无关联 / `FQ:` 查询失败；filter 对象 token = `O\|` + `S<len>:<actual_type>` + `\|` + `S<len>:<instance_id>` + `\|` + 按冻结 schema 固定顺序的 N 个属性 token）+ LF；**查询状态 token（含 `FQ:`）纳入 filter_hash 诊断输入**；任何 `FQ:` 存在 → `filter_hash` 的 baseline 状态必须为 `INVALID`/`NOT_ELIGIBLE`（不得作为 baseline） | 验证关联策略条件 |
| `full_hash` | `SHA-256( ASCII "fwcanon-v2.1-full\|store=<store>\|count=<n>\|base=<base_hash_hex>\|filter=<filter_hash_hex>\n" )` | 完整策略快照的确定性组合 |

- **两条 hash 输入流与逻辑记录的关系（D-2，GPT52）**：`base_hash` 只消费 `base_record`；`filter_hash` 只消费 `filter_record`（含 Name + InstanceID + 七类 filter 投影）；逻辑完整记录（基础五字段+身份+filter）不得直接作为任一 hash 输入；三条 hash 均由同一份已采集/验证/规范化的内存数据生成，不重新读取系统对象。
- **Header（含 schema 版本/store/count）纳入 hash；每条记录末尾 LF 纳入 hash；记录边界由 LF 终结符编码；schema 版本变更必须升版本并改变 header。**
- **补充固定项（GPT50/51/53）**：算法固定 **SHA-256**；输入为字节流（header 仅 ASCII，token 为 UTF-8 字节）；输出**小写 hex**；换行固定 **LF**；**空集合表示固定为 header（`count=0`）+ LF（无记录）**，hash 对该 header+LF 计算；`full_hash` 组合格式固定为 `fwcanon-v2.1-full|store=<store>|count=<n>|base=<64hex>|filter=<64hex>\n`（无歧义）；**`store` 必须是受限的、明确枚举的 ASCII 值**（仅冻结标识如 `PersistentStore`、`ActiveStore` 等；拒绝未知值；若需扩展须升 schema 版本）；**`count` 的唯一含义 = 本次完整、成功枚举并通过身份检查的规则总数**（任何对象读取失败、转换失败或规则遗漏 → 不得通过减少 count 生成局部 baseline，整体 FAIL/OPEN）；**JSON sidecar 逐项记录每个字段的原始值/规范化值/转换结果/失败原因与对应 canonical token 的映射**。
- **诊断 digest 与无效 baseline 输出契约（P0-5-A/B/C，GPT54）**：
  - **诊断流唯一定义（P0-5-A）**：`diagnostic_digest` 的唯一输入字节流 = `header_filter + Σ filter_record`（与 `filter_hash` 的输入流完全相同）：header 固定为 ASCII `fwcanon-v2.1-filter|store=<store>|count=<n>` + LF；记录按 `canonical_name_lower` 的 UTF-8 无符号字节序排序；每条 `filter_record` 的 token 编码（含 `FQ:` 查询失败 token）与 §4.3/§4.6 相同；记录以 LF 终结；算法 SHA-256、输出小写 hex。**该结果字段名只能是 `diagnostic_digest`，禁止写入 `filter_hash` 字段**。
  - **情况与字段输出（逐项写死）**：

| 情况 | canonical_status | base_hash | filter_hash | diagnostic_digest | full_hash | baseline_eligible | baseline_block_reasons |
|---|---|---|---|---|---|---|---|
| 采集、转换、解析均完整且无 `FQ:` | `OK` | `VALID`（hex） | `VALID`（hex） | `null`（固定） | `VALID`（hex） | `true` | `[]`（空数组） |
| 存在 `FQ:`，但诊断流完整可解析 | `OPEN` | `VALID`（可保留基础摘要） | `null`；`hash_status.filter=INVALID` | 按诊断流计算（小写 hex） | `null`；`hash_status.full=INVALID` | `false` | 至少含 `FILTER_QUERY_FAILED` |
| 转换失败或解析失败 | `FAIL` | `null`；`hash_status.base=NOT_COMPUTED`（未执行）或 `INVALID`（已尝试但校验失败） | `null`；`hash_status.filter=NOT_COMPUTED`（未执行）或 `INVALID`（已尝试但校验失败） | `null`（**仅当另有明确、完整、可解析的诊断输入定义时才可计算**；否则只保留原始失败证据，不生成貌似完整的 digest） | `null`；`hash_status.full=NOT_COMPUTED`（未执行）或 `INVALID`（已尝试但组合协议不符） | `false` | 至少含 `CONVERSION_FAILED` 或 `PARSE_FAILED`（及适用原因码） |

  - **`NOT_COMPUTED` / `INVALID` / `VALID` 唯一判定规则（P0-5-C-1，GPT55）**：`NOT_COMPUTED` = 输入流尚未完整形成、**未执行** hash 计算；`INVALID` = 已尝试计算，但输入流、校验或计算过程不符合协议；`VALID` = 完整输入流通过全部校验、hash 成功生成。`full_hash` 遵循相同规则：base 或 filter hash 尚未计算（`NOT_COMPUTED`）→ full hash 未执行 → `NOT_COMPUTED`；已尝试生成 full hash 但输入不符合组合协议 → `INVALID`；只有 base 与 filter 均为 `VALID` 时 full hash 才允许 `VALID`。
  - **`canonical_status` 与情况映射及混合异常优先级（P1-4-1 + L-4，GPT55/56）**：优先级 **`FAIL` > `OPEN` > `OK`**：存在已确认的转换失败或解析失败 → `canonical_status=FAIL`（**优先，即使同时存在 `FQ:`**）；不存在转换/解析失败但存在 `FQ:`/`QUERY_FAILED` → `canonical_status=OPEN`（规范化采集无法证明 filter 完整性）；完整采集且所有校验通过 → `canonical_status=OK`；不得由实现者临时选择。**`canonical_status` 只表示 canonical 数据完整性状态，不代替阶段 A 的任务验收状态**（R-3 查询失败 → R-3 P0 不得计为 PASS）。当转换/解析失败与 `FQ:` 同时存在时按优先级取 `FAIL`，`diagnostic_digest` 按 P0-5-C 规则（仅当另有明确完整可解析诊断输入定义时才可计算，否则 `null`）。
  - **`diagnostic_digest` 输出规则（P1-4-2，GPT55）**：正常成功且无 `FQ:` 时 `diagnostic_digest` 固定为 `null`；只有存在 `FQ:` 且诊断流完整可解析时才计算诊断流 SHA-256。
  - **字段规则（P0-5-B/C + P1-4）**：`hash_status` 为对象 `{"base": ..., "filter": ..., "full": ...}`，各值 ∈ {`VALID`, `INVALID`, `NOT_COMPUTED`}；`VALID` 时对应字段为小写 hex SHA-256；`INVALID` 或 `NOT_COMPUTED` 时对应字段必须为 `null`（**不得保留诊断值**）；`full_hash` 仅当 `base_hash` 与 `filter_hash` 均 `VALID` 时才允许 `VALID`，否则 `null` 且 `hash_status.full=INVALID`/`NOT_COMPUTED`；`baseline_eligible=false` 时 `baseline_block_reasons` 必须非空，`baseline_eligible=true` 时为空数组；`canonical_status` ∈ {`OK`, `FAIL`, `OPEN`}；任何转换失败或解析失败均不得提交完整 baseline（`canonical_status=FAIL`，`baseline_eligible=false`）；不可用/未计算的 hash 字段写出键且值为 `null`（不省略字段）。
- **两条 hash 输入流均以同一 `canonical_name_lower` 排序（P0-4，GPT53）**；`base_record` 与 `filter_record` 均使用规范化后的 Name（见 §4.2/§4.3）。
- 三个 hash 均为 SHA-256 小写 hex；对应 token 流文件 `canonical_base_<ctx>.txt`、`canonical_filter_<ctx>.txt` 与 sidecar 由同一内存规范化结构一次生成。

## 五、用户 / SYSTEM 双上下文交叉验证（**R-2**；GPT53 修正编号：本节不再称 R-6；R-6 仅指 §十 证据归档完整性复算）

- **四次采集顺序**：`user_1` → `user_2` → `system_1` → `system_2`（同一 PolicyStore=PersistentStore 主；ActiveStore 另报；每次采集独立 `snapshot_id` 并记录各自 `precheck_snapshot_id` / `postcheck_snapshot_id`；须在 schema 冻结后执行）。
- **先同身份两次比较**（user_1 vs user_2；system_1 vs system_2）→ 若不一致：**同上下文采集不稳定 → FAIL，不得建立 baseline**；
- **再跨身份比较**（user vs system）→ 不一致：停止并报告（定位差异来源；不得把两身份差异直接当成系统错误去修；区分策略语义字段 vs 环境/展示属性）。
- **每次采集元数据**：开始/结束时间、进程身份及权限上下文、PowerShell 版本、NetSecurity 模块版本、OS 版本、Culture / UI Culture、PolicyStore、schema 版本、采集是否完整、查询错误及异常数量、snapshot_id。
- **采集期间规则变化检测（细化）**：在每次采集开始与结束时各取完整快照（**完整规则及关联 filter 的 canonical 规范化结构**，不只比数量与 GUID 集合），任一字段（Action/Enabled/Profile/filter 条件等）差异 → **整次比较作废**，不能通过排序或忽略差异继续建立 baseline；**检测边界写明**：仅靠开始/结束两次快照无法绝对排除期间发生后又恢复的瞬时变化，报告须保留此限制（并同步写入 R-2 结果模板，不能只留在设计正文）。
- **产出**：`canonical_user_1.{txt,json}`、`canonical_user_2.{txt,json}`、`canonical_system_1.{txt,json}`、`canonical_system_2.{txt,json}`、`canonical_diff_user.json`、`canonical_diff_system.json`、`canonical_diff_cross_context.json`（逐规则/逐字段差异）。
- **判定**：仅当同身份两次一致且跨身份一致（count/逐条记录/排序/字段值/PolicyStore/schema 全部一致）→ 建立 baseline（base_hash + filter_hash + full_hash + profiles canonical baseline）；否则停止并报告，不创建 dummy 规则。

## 六、guard 删除边界与恢复验收（P0-3 / P0-4 / R-9）

### 6.1 expected_object 防篡改：外部受保护完整性锚（P0-3）

- **两阶段身份记录（P0-1，GPT53）**：
  - 阶段一（dummy 创建前）：创建受保护的 `expected_object_plan.json`（保存预定字段：预期 GUID、Program 路径与 sha256、Direction/Action/Enabled/Profile 预期值、创建时间、run-id、group、task 名等可预先确定信息；**不含尚未生成的 InstanceID**），由外部锚 `expected_object_plan.sha256` 保护，写入后回读验证；
  - dummy 创建后：**立即读取实际对象的 Name、InstanceID、类型及关键属性**；
  - 在受保护目录中生成最终 `expected_object.json`（将实际 InstanceID 与预期计划绑定），并生成独立外部锚 `expected_object.sha256`，写入后回读验证；
  - **在此之后才允许注册任务**；SYSTEM 执行前再核验最终 `expected_object.json`、锚、任务参数和任务 SD；
  - 若实际环境能够证明 InstanceID 可预先指定，也可采用预先指定方案，但**必须有真实 API 和行为证据，不能在文档中默认成立**。
- `expected_object.json` 记录：规则 GUID `Name`、DisplayName、InstanceID、Program 路径、Program 文件 sha256、Direction/Action/Enabled/Profile 原始值、创建时间、run-id、group、task 名。**文件内部不包含自身 SHA256 字段（禁止自哈希循环）。**
- **外部受保护完整性锚**：
  - 在 expected_object.json **文件外**保存其 SHA256（如受保护目录下的 `expected_object.sha256` 锚文件，和/或绑定进受保护的任务参数/受限 ACL 元数据）；
  - **先建立受保护目录并加固 ACL，再创建相关文件**（锚与目标文件均在受保护目录内）；
  - 锚不能由普通用户与目标文件一起替换（ACL 仅 SYSTEM/Administrators 可写；锚路径/内容与任务参数绑定）；
  - SYSTEM 任务执行前重新计算 expected_object.json 的 SHA256，与可信锚比较；**不一致立即 FAIL 停止**；
  - 文件**创建者与创建时间**必须来自可信记录（锚文件受保护元数据/任务参数/独立受保护记录），**不能仅信任 JSON 自报字段**；
  - 任务参数及其安全描述符也纳入信任链（§7）。
- **锚独立性与创建时序（GPT50/51）**：
  - 锚的具体位置：受保护目录内独立锚文件（如 `C:\ProgramData\bench-pilot-guard\<run-id>\expected_object.sha256`）+ 绑定进受保护任务参数（记录锚路径与 SHA256）；**SYSTEM 执行时实际读取的是该受保护锚**；
  - 有权修改锚的主体：仅 SYSTEM/Administrators（ACL 限制）；普通用户不能通过父目录权限、继承 ACL 或任务配置权限替换锚；
  - **父目录前置条件与创建时序**：受保护父目录（`C:\ProgramData\bench-pilot-guard\`）必须先验证为 SYSTEM/Administrators 控制（检查 ACL、所有者、重解析点/路径重定向风险）；创建 run-id 子目录时显式设置受限 ACL，创建后立即复核 owner/ACL/是否为重解析点，再创建 expected_object 与锚；**不能仅凭创建后的 ACL 正确就推断创建过程安全**（避免父目录可被普通用户控制时在加固前目录对象/路径被抢先替换或重定向）；
  - **任务 Action、参数、脚本路径与任务安全描述符全部在信任链内**；锚的创建与绑定之间不得存在未加固时间窗口（先加固再写入，写入后读回校验）。
- 不能仅依赖同目录下另一个可被普通用户修改的 hash 文件。
- **威胁模型边界（GPT52）**：当前设计信任 **SYSTEM 与 Administrators**（受保护目录允许它们修改）；保护目标是**阻止普通用户或低权限主体篡改**，**不抵御已经获得本机管理员权限的攻击者**；任务参数与任务 SD 的实际可信性需在 D1 中实测验证，不能因为锚文件受保护就认为整条任务执行链自动受保护。

### 6.2 删除前预检与 TOCTOU（P0-4）

- **把「唯一对象身份校验」定义为完整的事务前置条件**，不只是删除命令中的参数选择。
- **预检（删除前，一次性整体判断）**：仅在 `PersistentStore` 查询 `Group=<run-group>` 规则集合：
  - 必须**恰好 1 条**；
  - 其 `Name`==预期 GUID（严格格式+小写归一化，格式以实测冻结）、DisplayName==预期、`ApplicationFilter.Program`==预期路径且该文件 sha256==预期、Direction/Action/Enabled/Profile==预期（语义与实测冻结映射一致）、InstanceID==预期；
  - 同一 GUID 查询到多个对象 → fail-closed；目标不存在 → fail-closed；任何字段不匹配/无法读取/归属不明 → **FAIL，不删除任何规则，保留现场**。
- **TOCTOU 风险处理（准确表述，不宣称消除）**：
  - 删除前再次读取目标规则并再次确认 GUID、InstanceID 和关键字段，只是**缩小**竞态窗口，**不等于原子地验证并删除同一个对象**；二次读取后到删除命令执行前仍存在竞态窗口；
  - **明确检查当前删除接口是否提供原子身份校验能力**（如 `Remove-NetFirewallRule -Name <GUID> -PolicyStore PersistentStore` 是否有身份条件删除语义/等效能力）；**不提供 → 明确记录剩余竞态风险**；
  - 在受控执行环境减少并发修改（记录执行期间无其他并发修改的证据/尝试，如会话/操作记录；无法证明→记录限制）；
  - 仅执行 `Remove-NetFirewallRule -Name <expected GUID> -PolicyStore PersistentStore` 一条；
  - **删除后不仅检查目标 GUID 消失，还重新检查**：Group 完整对象集合（count==0）；同名对象；同 GUID 对象；InstanceID 变化；出现同名/同 GUID 不同 InstanceID → fail-closed；
  - 一旦**无法证明删除对象仍是预期对象 → FAIL**；
  - 不引入未经验证的复杂机制来追求所谓绝对原子性；保护能力边界准确写入报告。

- **接口状态（GPT52）**：`Remove-NetFirewallRule -Name <GUID> -PolicyStore PersistentStore` 目前只是设计中的**候选调用方式，不是已经验证的安全接口**；是否支持预期参数、是否确实限制目标 Store、是否具备原子身份删除能力，均需真实环境核验；实际删除能力在实测前记 `NOT VERIFIED`。
- **删除接口能力不足时的 D1 执行阻断门禁（P0-6，GPT53）**：若最终核验发现删除接口不具备原子身份校验能力，则「删除前再次读取 + 删除后检查」不能证明删除的就是同一个对象；**D1 正式任务书必须把此条件转为明确执行门禁：无法取得足以证明删除目标身份的接口语义或等效控制措施 → D1 不得执行**；不能以「报告中披露风险」替代目标身份安全前提；不能在事后通过删除后快照反向证明删除动作当时没有竞态。
- **正式实施前的实际环境核验项（GPT50/51，设计阶段不提前宣布解决）**：①`Get-NetFirewallRule` 返回对象的实际身份字段；②`Name` 是否确实为预期 GUID 格式；③`InstanceID` 的实际类型和唯一性；④`Remove-NetFirewallRule` 的实际参数集和删除语义；⑤删除操作的 PolicyStore 范围；⑥删除后如何检查 Group 中的完整对象集合；⑦是否存在同名、同 GUID 或 InstanceID 被重建的情况。**不能仅凭设计文档假定 `Remove-NetFirewallRule -Name <expected GUID>` 能精确限定 PersistentStore 中的目标对象；必须核对实际 cmdlet 参数和运行环境语义。**

### 6.3 同名对象/对象重建（R-9）

- GUID 严格格式校验（格式以真实环境实测冻结）；大小写规范化；
- 查询只针对预期 PolicyStore（PersistentStore）；
- 同一 GUID 查询到多个对象 → fail-closed；目标对象已消失（删除前）→ fail-closed；删除后出现同名但不同 InstanceID 的对象 → fail-closed。

### 6.4 删除后核验与 profiles

- 组内 count==0；重新采集 canonical hash == **已验证 baseline**（base_hash/filter_hash/full_hash 同 schema/store/count）；canonical profiles == **baseline profiles**（与基线比，不只比 guard 前后）；同名不同 InstanceID 检查；任一不等 → **FAIL**。
- **baseline 前提（GPT53）**：只有 baseline 本身在 R-1～R-3 阶段通过完整性和一致性验证后，才允许作为 D1 的比较基准。

## 七、执行环境安全与 ACL 信任链（P0-6）

- **信任链**：`受保护的目录 → 受保护的脚本 → 受保护的 expected_object → 受保护的完整性锚 → 受保护的 baseline → 受保护的任务配置（含任务参数及安全描述符）→ SYSTEM 执行 → 受控结果写入`。
- 受保护对象至少包括：脚本目录、guard 脚本、`expected_object.json`、完整性锚、baseline、任务参数、结果写入目录、临时文件、任务定义及其引用路径、任务对象安全描述符。
- 目标目录：`C:\ProgramData\bench-pilot-guard\<run-id>\`（ACL 仅 SYSTEM/Administrators 可写）或等效 ACL 加固；**先建立目录并加固 ACL，再创建相关文件**；记录 before/after ACL。
- **有效权限分析（不只静态 ACL 文本；GPT50/51）**：
  - 必须考虑：**Allow 与 Deny ACE；继承标志和继承来源；用户及嵌套组 SID；所有者权限；相关系统特权；路径中的重解析点或其他路径重定向风险；任务引用文件本身的 ACL**；父目录继承权限；目录级 `DeleteChild`；上级目录替换；任务对象自身安全描述符；
  - 普通用户是否具备 Write/Modify/FullControl/Delete/DeleteChild/WriteDACL/WriteOwner；
  - 任务执行期间是否可替换脚本；任务注册后普通用户能否修改 Action、参数或执行路径；
  - 任务超时、异常和系统重启后是否留下残留任务；
  - 结果文件是否可能被提前创建、替换或重定向；
  - **不能仅枚举 `Get-Acl` 的 Access 列表就断言普通用户没有写权限**；权限分析结论分为：①已能证明的静态权限结论 ②因主体组信息或系统安全描述符缺失而无法确定的部分 ③必须通过运行时行为测试才能确认的部分（阶段 A 保持 `NOT VERIFIED`，不得用破坏性测试补证）。
- **有效权限分析不是简单枚举 ACE（GPT52/53）**：必须有实际计算或核验方法——用户嵌套组 SID 如何展开、Deny ACE 如何处理、所有者权限如何纳入、特权如何识别，都需要明确证据来源；不能实现的部分必须保留 `NOT VERIFIED`；**不能根据 ACL 文本推断 PASS**。
- **任务对象安全描述符只读获取方式（写死）**：`Get-ScheduledTask`/`Export-ScheduledTask` 只能提供任务定义信息，**不能单独证明普通用户是否有权限修改任务**；必须另用只读方式读取任务对象安全描述符（优先 Task Scheduler COM API `IRegisteredTask.GetSecurityDescriptor` 或等效只读 API/SDDL 读取，并辅以任务文件/注册表项 ACL）；**任务对象安全描述符、任务文件权限、相关注册表权限、Action 引用路径的 ACL 分开记录；某一项不可用不得由其他项 PASS 代替**；**具体可用 API 以 R-4 实测为准；不可用 → 记 NOT VERIFIED，不得以任务定义代替权限证明**。
- 结果文件采用临时文件+原子替换；**临时文件必须在受保护目录内**；最终文件写入不得因权限问题退化成不安全备用路径。
- 任务安全：唯一任务名；SYSTEM/ServiceAccount/Highest；一次性触发 + `ExecutionTimeLimit`；故障/超时/重启后残留任务检查；自注销失败状态。
- R-4 不出笼统 ACL PASS：按四部分（文件/目录 ACL、任务配置权限、实际执行路径、任务生命周期与残留）+ 有效权限分析分别给结论。
- 除本次 dummy 外不触碰其他规则；**不因全局 hash 或其他变化清理任何其他规则**。

## 八、Fail-closed 状态机（P0-7）

```
INIT
  ↓
PRECHECK ──FAIL──→ STOP
  ↓
BASELINE_VALIDATED
  ↓
DUMMY_CREATED
  ↓
TASK_REGISTERED_INERT（任务已注册但处于禁用/不会自动触发状态；尚未启动）
  ↓
TASK_VERIFIED（阶段二：实际任务 Action/参数/身份/任务 SD/引用文件与执行路径 ACL/与预定配置一致）──FAIL──→ STOP_AND_PRESERVE_EVIDENCE
  ↓
EXPLICIT_START_AUTHORIZED（授权操作者显式启动；记录时间/操作者/任务状态/启动结果）──FAIL──→ STOP_AND_PRESERVE_EVIDENCE
  ↓
GUARD_RUNNING ──FAIL──→ STOP_AND_PRESERVE_EVIDENCE
  ↓
TARGET_DELETED
  ↓
POSTCHECK ──FAIL──→ STOP_AND_PRESERVE_EVIDENCE
  ↓
RESULT_VERIFIED（临时验证结果 / 中间记录；不是最终 PASS）
  ↓
TASK_CLEANUP ──FAIL──→ ACCEPTANCE_OPEN（保留残留现场；人工处理另行授权）
  ↓
FINAL_RESULT_WRITE ──FAIL──→ ACCEPTANCE_OPEN / FAIL
  ↓
PASS（D1 运行验收）
  ↓
EVIDENCE_SEALING（独立验收：冻结 MANIFEST → 伴随 hash → 纳入归档 → 归档 SHA256 写外部受保护交付记录）──FAIL──→ 证据封存 OPEN（不影响已成立的运行验收，但不得宣布完整交付）
```

- 任何阶段失败都不能跳过状态检查直接进入下一阶段；每次状态转换写证据（时间线、身份、输入、输出、退出码）。
- **三类输出分开**：中间过程记录（日志/步骤记录）、临时验证结果（RESULT_VERIFIED 之前）、最终验收结果（FINAL_RESULT_WRITE 之后）。**最终 D1 PASS 只能在任务清理成功（TASK_CLEANUP 通过）并完成最终结果写入后成立**；最终结果文件必须反映包括任务清理在内的全部验收条件；**最终结果文件写入失败 → 整体 acceptance 仍 FAIL/OPEN，不能依赖其他日志宣布 PASS**。
- **任务注册静默门禁（P0-2，GPT53）**：注册时任务必须处于**禁用状态**，或采用不会自动触发的明确注册方式；注册完成后不得因时间、登录、启动、事件或其他触发条件自动运行；读取实际任务并完成 Action、参数、身份、SD、引用文件 ACL 核验；只有 `TASK_VERIFIED=PASS` 后，才由授权操作者**显式启动**（`EXPLICIT_START_AUTHORIZED`）；实际启动动作必须记录时间、操作者、任务状态和启动结果；**如果无法证明任务在核验前不会自动运行，则停止，不允许注册或启动**（不能只写「启动前验证」，必须确保「验证前不会启动」）。
- **D1 正式任务书必须写清的操作方式（GPT54 §五 执行层补充）**：`TASK_REGISTERED_INERT → EXPLICIT_START_AUTHORIZED` 的实际操作方式——如何保持任务静默（禁用/不自动触发）、核验通过后如何显式启动、如何确保启用或启动操作不会让其他触发器抢先执行；不得在 D1 实施时临时决定。
- **具体处置写死**：
  - `DUMMY_CREATED` 之后发生失败 → 冻结现场：停止后续、**不自动删除任何规则**、不重试删除；生成 FAIL 报告 + 现场清单（任务/规则/文件/进程/时间线）；清理只能按 D1 任务书中**预先列明且单独授权**的失败现场清理程序执行（仅本轮 run-id 对象），或留待用户决定；
  - guard 没有成功启动时 → 由 D1 操作者（已授权主体）负责在记录现场后清理，不得由其他主体删除任何规则；
  - SYSTEM 任务无法自注销 → 写明确失败状态（`TASK_CLEANUP_FAILED` / `ACCEPTANCE_OPEN`），报告残留任务名/路径/参数，**保留任务残留现场**并写明后续人工处理授权要求，不得宣称 PASS；
  - 结果 JSON 写入失败 → 必须判 FAIL；**不能把其他日志中的成功信息当成最终 PASS**；
  - 删除动作成功但后验 hash/完整性失败 → **必须保留 FAIL**。
- **D1 失败后 dummy 规则残留与清理责任（GPT50/51/52；D-6）**：
  - 两类清理对象分开记录：**临时 SYSTEM 任务** vs **dummy 防火墙规则**（不是同一个东西）；
  - `DUMMY_CREATED` 之后失败 → 设计选择=保留现场、不自动删除任何规则；**dummy 规则可能残留**；
  - **现场保管责任 vs 实际清理授权分开**：D1 操作者（已授权主体）负责停止、报告、保留现场（FAIL 报告 + 现场清单）；**删除 dummy 规则或清理任务必须依据明确授权**（预先列明的清理程序或用户单独授权）；**未获授权时不得擅自清理**；
  - 清理失败 → 整体 acceptance 持续 `OPEN`；清理失败必须**单独记录**，不能覆盖原始失败；**任务清理失败与 dummy 规则残留分别记录**；
  - **不得为了清理 SYSTEM 任务而误删 dummy 规则，也不得为了恢复 dummy 规则而扩大到真实规则**。
- **expected_object / 任务配置验证 / 实际任务注册 / 任务 SD 核验时序（D-4，GPT52/53；两阶段验证 + 两阶段身份记录）**：
  - **阶段一（创建 dummy 之前）**：确认父级目录安全前置条件 → 建立并验证受保护目录 → 建立 `expected_object_plan.json` 与外部锚 `expected_object_plan.sha256`（计划文件：预期 GUID、Program 路径与 sha256、预期属性、run-id/group/task 名等可预先确定信息，**不含尚未生成的 InstanceID**）→ 重新读取并验证计划文件/锚/ACL → 验证**任务配置计划**（预定任务名、SYSTEM 身份、Action 路径、精确命令与参数、工作目录、输出目录、ExecutionTimeLimit、触发方式、自注销要求）→ 验证脚本路径与 SHA256 → 验证预期任务名/身份/参数及其可信来源；**此时任务尚未注册，不得把预定配置称为「任务 SD 已验证」**；
  - 阶段一通过 → **才允许创建 dummy 规则** → **立即读取实际对象的 Name、InstanceID、类型及关键属性** → 在受保护目录中生成最终 `expected_object.json`（实际 InstanceID 与预期计划绑定）→ 生成独立外部锚 `expected_object.sha256` → 写入后回读验证 → **在此之后才允许注册 SYSTEM 任务（`TASK_REGISTERED_INERT`）**；
  - **阶段二（任务注册之后、SYSTEM 启动之前）**：读取实际注册任务（`Get-ScheduledTask`/`Export-ScheduledTask`）→ 核验真实 Action、参数、运行身份 → 读取任务对象安全描述符（`IRegisteredTask.GetSecurityDescriptor` 或等效只读方式；不可用→`NOT VERIFIED`/FAIL 停止）→ 核验任务引用文件与执行路径 ACL → 核验实际任务与预定配置**完全一致** → 阶段二通过（`TASK_VERIFIED`）→ 授权操作者显式启动（`EXPLICIT_START_AUTHORIZED`）→ **才允许 SYSTEM 执行（`GUARD_RUNNING`）**；
  - 若实际环境能够证明 InstanceID 可预先指定，也可采用预先指定方案，但必须有真实 API 和行为证据，不能在文档中默认成立。
  - 后续：删除前重新核验 → 删除后验证完整对象集合 → 清理临时任务 → 写入最终结果 → 满足所有条件才提交运行验收 PASS → 证据封存。
- **最终 PASS 严格提交条件（GPT50/51）**：至少同时满足：①目标身份检查通过；②删除动作符合预期；③删除后对象集合验证通过；④完整性检查通过；⑤临时 SYSTEM 任务清理通过；⑥最终结果文件成功写入；⑦结果文件回读或 hash 验证通过；⑧所有必需证据完整。任何一项失败不能先输出 PASS 再补写报告；任务清理失败→保留现场并保持 OPEN；最终结果写入失败→不能把临时验证结果当作最终 PASS。
- **D1 运行验收 vs 证据封存验收（D-5，GPT52；两层分开表达）**：
  - **D1 运行验收**：恢复动作、完整性验证、临时 SYSTEM 任务清理、最终结果文件写入与回读/hash 校验均成功；最终运行结果文件**不需要**提前包含尚未产生的归档 hash；
  - **D1 证据封存验收**：运行验收后生成 MANIFEST（不含 MANIFEST 自身与伴随文件）→ 计算 MANIFEST SHA256 写入伴随文件 → 将 MANIFEST 与伴随文件纳入最终归档 → 计算归档 SHA256 → 写入归档外部交付记录；
  - 两层状态分别记录（如运行验收 PASS + 证据封存 PASS/FAIL/OPEN）；证据封存失败不得宣布完整交付，但不反向改变已成立的运行验收结果。
- **证据封存与外部交付记录（GPT52/53）**：`MANIFEST.sha256` 与 `MANIFEST.sha256.sha256` **包含在最终归档内**（由归档 hash 保护）；归档 SHA256 保存在**归档外部**的受保护交付记录 `C:\ProgramData\bench-pilot-guard\<run-id>\delivery_record.json`（ACL 仅 SYSTEM/Administrators 可写；记录归档文件名/大小/SHA256/生成时间/run-id）并在交付给 GPT/用户的报告正文中列出同一 SHA256（外部独立副本）；**归档 hash 不得仅写在归档同目录、无独立保护的普通文本文件里就宣称完成独立完整性证明**；**`delivery_record.json` 不得进入它所记录的那个归档，也不得通过递归打包方式将其重新纳入归档**；其路径、创建者、ACL、写入时间和回读校验应单独留证。
- **最终验收状态**：只有恢复动作、完整性验证、任务清理和最终结果写入**全部通过**，才允许生成新的 D1 PASS（运行验收）；证据封存状态单独表达。
- **最终状态维度分开（GPT53）**：D1 运行验收 = `PASS`/`FAIL`/`OPEN`；D1 证据封存 = `PASS`/`FAIL`/`OPEN`；整体交付根据两者分别表达；**不能把「运行验收 PASS」写成「完整交付 PASS」，除非封存也通过**。

## 九、D1 修复复验两阶段结构（不变）

- **阶段 A：只读前置核验（R-1～R-4）**：不涉及规则删除；不创建 dummy；不注册/启动 SYSTEM 任务（除另行单独授权）；不改任何规则/profile/开关；产出完整前置核验报告；**所有 P0 项通过后**才能申请 D1；R-1～R-4 全过 ≠ 自动获得 D1 执行授权。
- **阶段 B：D1 修复复验（需单独明确授权）**：最长 30 分钟；仅 dummy 规则；新 run-id、新证据目录；使用已验证 canonical baseline；不触碰真实规则；不覆盖旧 FAIL；任一预检失败即停止；按 §8 状态机。
- **D1 前置门禁（P0-6，GPT53）**：若无法取得足以证明删除目标身份的接口语义或等效控制措施 → D1 不得执行；不能以报告披露风险替代目标身份安全前提。
- **D1 任务书操作方式补充（GPT54）**：须写清 `TASK_REGISTERED_INERT → EXPLICIT_START_AUTHORIZED` 的实际操作方式（如何保持静默、核验后如何显式启动、如何确保启用或启动不会让其他触发器抢先执行）。
- R-5（Docker AI 只读调查）与 R-6（证据归档完整性复算）独立处理，不与 D1 共用执行窗口/PASS。
- 当前阶段 A 执行未授权；SYSTEM 上下文采集（身份只读/创建/启动临时 SYSTEM 任务）均需单独明确授权（见任务书 v1.3.4）。

## 十、R-1～R-6 只读核验计划（按 GPT50 §三/§四修订）

| 编号 | 性质 | 必须输出/要求 |
|---|---|---|
| R-1 | P0 · 阶段 A | 两 Store 分开采集（正式采集在 schema 冻结后执行；与 R-3 共用同一正式采集结果）；**匹配键**=GUID+InstanceID+对象类型+来源信息组合（不单字段模糊匹配），分别处理同 GUID 多对象/同 InstanceID 多对象/一侧缺失/同身份字段不一致；输出两 Store 数量/名称 GUID/来源/基础字段/关联 filter/只在一侧规则/字段不一致规则/查询失败/未识别字段；**记录实际查询命令、参数、对象数量、错误信息**（不只最终 JSON）；`PolicyStoreSource` 等属性本机不支持→明确记录属性不可用，不省略后宣称完整；ActiveStore 仅只读对照，不修改/同步/合并 |
| R-2 | P0 · 阶段 A | 四次采集（user_1/user_2/system_1/system_2；schema 冻结后执行；每次独立 snapshot_id + precheck/postcheck）+ 元数据 + 三个 diff；先同身份比较再跨身份；**SYSTEM 未授权未执行时：用户上下文 PASS、SYSTEM NOT AUTHORIZED/NOT EXECUTED、R-2 整体 OPEN、阶段 A 不能宣称全部 P0 通过**；SYSTEM 采集/临时任务创建/启动均单独授权；完整快照变化检测；不把差异当系统错误直接修 |
| R-3 | P0 · 阶段 A（单独只读任务） | 发现与关联采集算法（§4.4；schema 冻结后与 R-1 共用同一正式采集结果，不是早期探索性枚举结果）；逐规则×逐 filter 查询状态；命令与参数；实际类型；稳定标识与唯一性；原始值与类型；规范化 token；未识别字段；**多对多**关联关系与关联数量；采集前后完整快照一致；与 R-1 共用同一采集结果/snapshot_id |
| R-4 | P0 · 阶段 A | 四部分结论：①文件/目录 ACL（含有效权限分析）②任务配置权限（含任务对象安全描述符只读获取方式）③实际执行路径 ④任务生命周期与残留；**区分当前任务不存在 vs 历史自注销已验证**（分别记录：当前是否存在/历史注册记录/执行记录/自注销成功直接证据/人工删除或其他清理证据；无历史证据→NOT VERIFIED，不能凭当前不存在判自注销 PASS）；**不得通过写测试证明权限**（静态权限分析与实际行为验证分开） |
| R-5 | P1 · 独立计划 | Docker AI 只读调查：区分 Model Runner / Inference / Docker AI / 其他组件；只读设置/日志/官方说明/本机可见记录；不主动打开功能/不拉资源/不做网络测试；区分已观察/官方文档/本机日志/仅配置推测/尚未验证 |
| R-6 | P1 · 独立计划 | 独立工作目录；不改已有 evidence 目录；复算结果存新的只读归档目录；记录原始压缩包 SHA256/大小/来源与时间/解压工具版本/文件数/目录结构/MANIFEST 条目/每文件实际 SHA256/缺失额外重复文件/curl 本体是否存在及 hash 对照；不可取得→保留 OPEN |

- R-1～R-4 只读核验任务书另附：`外部Docker试跑-阶段B-R1-R4只读核验任务书-v1.3.4-20261228.md`（**未授权执行**；SYSTEM 上下文只读采集方式需单独授权/另行明确；snapshot_id/precheck/postcheck 关系、MANIFEST 双排除与外部交付记录见任务书 §一/§六）。
- **共性要求（GPT50 §四）**：
  - 证据目录与 run-id 一一对应：`evidence-stageb/r1r4/<run-id>/{R1,R2,R3,R4,raw,reports,MANIFEST.sha256}`；
  - **snapshot_id 关系**：`snapshot_id`=一次正式规范化采集；`precheck_snapshot_id`=该次采集开始前完整快照；`postcheck_snapshot_id`=该次采集结束后完整快照；三者不得混用；R-1/R-3 共用同一份实际采集结果与同一 snapshot_id；R-2 四次身份采集为四份独立 snapshot（各带独立 precheck/postcheck）；
  - **MANIFEST 双排除与外部交付记录**：MANIFEST 记录所有其他证据文件（不含 MANIFEST 自身与 `MANIFEST.sha256.sha256`）；生成顺序=冻结 MANIFEST → 写伴随文件 → 将 MANIFEST 与伴随文件纳入最终归档 → 生成归档 → 归档 SHA256 存归档外部受保护交付记录（`C:\ProgramData\bench-pilot-guard\<run-id>\delivery_record.json` + 交付报告正文副本）；归档 SHA256 不得仅写在归档同目录无独立保护的普通文本文件里；delivery_record.json 不得进入其所记录的归档、不得递归打包纳入归档；其路径/创建者/ACL/写入时间/回读校验单独留证；
  - 所有机器可读输出统一状态枚举：`PASS` / `FAIL` / `OPEN` / `NOT VERIFIED` / `NOT AUTHORIZED` / `NOT EXECUTED` / `QUERY_FAILED`；**未执行项目不得从统计中排除使整体报告显示 PASS**；
  - **只读核验与实际安全性证明分开**：当前 ACL 正确≠执行期间不会替换；当前任务配置正确≠未来任务注册后不可修改；当前规则集一致≠未来无并发修改 → 作为设计风险/NOT VERIFIED 保留，不在阶段 A 做破坏性测试。

## 十一、1a 状态口径与勘误引用规则（不变）

- **权威口径文件**：`外部Docker试跑-阶段B-1a复核口径与开放阻断项-v1.1-20261227.md` 保持当前权威口径。
- **引用规则**：后续引用 1a 结果必须以 v1.1 勘误为准，不允许从旧报告复制已被更正的数字；旧 1a 报告正文不修改；另建勘误指向说明 `外部Docker试跑-阶段B-1a前置准备报告-勘误指向-v1.1-20261228.md`；`restore_guard_result.json` FAIL 原样保留。
- **证据复核边界**：本机 MANIFEST 校验通过 ≠ 独立下载解压逐文件复算；现阶段独立复算尚未完成（R-6）。
- **E-5 关闭条件**：只有下一轮基线、试验前后磁盘差异和相关文件写入证据能够解释本轮变化，才允许重新评估 E-5；不能因下一轮无明显变化就自动判定上一轮未解释变化已解决；不删除临时文件归零、不修改原始基线。
- **必须保留的总结句**（GPT49 原文）：
  > 1a 已完成限定范围内的前置准备和 dummy 规则恢复动作；restore-guard 自验证仍为 FAIL，精确规则身份删除保护尚未实现，整体 acceptance 为 OPEN。Docker AI 其他功能外联、E-5 磁盘变化原因及网络隔离等事项仍未验证。1b 和受控拉取未获授权。

## 十二、执行边界（不变）

- **当前可以做（仅文档/只读分析）**：修订设计文档；制定 R-1～R-6 只读核验计划；对已有证据进行分析；整理字段清单和 canonical 规范；编写尚未执行的实施任务书；对既有证据包进行独立复核（前提是取得相应文件）。
- **当前不可以做（未授权）**：修改 `restore_guard.ps1`；执行 D1 修复复验；创建新的 dummy 规则；创建或启动新的 SYSTEM 任务；修改真实防火墙规则；修改 Public profile；修改 `EnableDockerAI`；Docker 镜像 pull；代理或网络测试；build / runtime / 题目容器 / Agent A / 模型；E 盘迁移；非试点资源清理；1b / 受控拉取。
- **即使 R-1～R-4 全部通过**，也只是获得申请 D1 修复复验的条件，不是自动获得 D1 执行授权（不构成 D1 的执行授权，也不意味着可以提前修改脚本、创建 dummy 或注册 SYSTEM 任务）；**即使 D1 最终通过**，也不会自动获得 1b 授权。
- **阶段 A 整体状态计算规则（GPT50/51）**：全部必需 P0 实际通过 → 可申请 D1 任务书（**仅意味着可进入下一阶段文档起草，不意味着可直接改脚本或执行 D1**）；任一 P0 为 `OPEN`/`NOT VERIFIED` → 不得进入 D1 申请；任一 P0 为 `FAIL`/`QUERY_FAILED` → 阶段 A 未通过；`NOT AUTHORIZED` 不能替代 `PASS`；未验证事项不得从统计中排除。
- **SYSTEM 相关授权拆分**（GPT50 §三 R-2）：普通用户上下文只读采集=按普通只读核验授权；**SYSTEM 身份只读采集=单独授权；创建临时 SYSTEM 任务=单独授权；启动临时 SYSTEM 任务=单独授权**；自注销与残留核验=纳入该任务明确授权范围；失败后残留任务清理=提前列明处理边界，未覆盖另行授权。授权文本至少包含：唯一任务名及 run-id、执行脚本路径和 SHA256、SYSTEM 身份、精确命令及参数、允许访问对象、输出目录、最长执行时间、自注销要求、失败停止和残留处理策略。

## 十三、下一步顺序（GPT50 §五/§八）

1. v1.2.7 文档修订（本文件，落实 GPT56 最小整改 L-4：混合异常 canonical_status 优先级 + 状态层级区分）→ 不改脚本。
2. R-1～R-4 只读核验任务书 v1.3.4 修订（另附）→ 同步状态优先级、状态层级区分与版本引用。
3. **联合冻结复审**（GPT 审 v1.2.7 + 任务书 v1.3.4 是否一致、版本引用是否统一）。
4. 用户单独授权阶段 A（普通用户只读核验；SYSTEM 采集按独立授权执行）。
5. 阶段 A 执行与独立审查（所有 P0 必须通过，不允许用 NOT AUTHORIZED 替代 PASS）。
6. 起草 D1 正式实施任务书（重新明确 run-id、30 分钟窗口、现场保留、停止条件和验收标准）。
7. 用户单独授权 D1（未授权前不改脚本、不创建 dummy、不注册 SYSTEM 任务）。
8. R-5 / R-6 独立处理；阶段 B 开放阻断项（E-5/E-6/网络隔离/反绕过）分别判断。

## 十四、请 GPT 联合冻结复审确认（v1.2.7 完整正文 + 任务书 v1.3.4）

> 说明：**本文件即 v1.2.7 完整正文**；已按 GPT建议56 最小整改 L-4 完成：混合异常 canonical_status 优先级（`FAIL` > `OPEN` > `OK`）+ 状态层级区分（canonical 数据状态 vs 阶段 A 任务验收状态），并统一版本引用为 v1.2.7 / 任务书 v1.3.4。本次随附 00 说明 + 本文件 + 任务书 v1.3.4 + 回执，请联合冻结复审。

1. v1.2.7 是否已落实 GPT建议56 最小整改 L-4：混合异常优先级 `FAIL` > `OPEN` > `OK`（存在已确认转换/解析失败→`FAIL` 即使同时有 `FQ:`；无转换/解析失败但有 `FQ:`/`QUERY_FAILED`→`OPEN`；完整采集且全部校验通过→`OK`）；`canonical_status` 只表示 canonical 数据完整性状态、不代替阶段 A 任务验收状态（R-3 查询失败→R-3 P0 不得计为 PASS）；§4.3 的 `FQ:` 表述已精确化？是否可联合冻结为 D1 修复复验设计基线（仍待阶段 A 只读 R-1～R-4 通过 + 用户单独授权 D1）？
2. 另附 `外部Docker试跑-阶段B-R1-R4只读核验任务书-v1.3.4-20261228.md` 是否可接受并联合冻结为阶段 A 任务书（版本引用已统一为 v1.2.7 / v1.3.4）？
3. 是否同意：联合冻结后进入用户单独授权阶段 A → 阶段 A 执行与独立审查 → 再起草 D1 正式实施任务书交审（不提前执行）？

---

*ZCode 主会话，2026-12-28；restore-guard 修复设计 v1.2.7（按 GPT建议56 最小整改；未实施、未执行）。*
