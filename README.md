# 大明王朝 1566 · 多 AI Agent 协同系统设计

> **Hide your reality behind the imperial system.**
>
> 基于《大明王朝 1566》政治制度的多 Agent 编排框架

---

## 📜 项目目标

设计一个比 edict（三省六部制）更深入的**大明王朝政治制度**多 AI Agent 协同系统。

**核心理念：**
- edict 解决"怎么有序分工"
- 大明版解决"怎么在不完全信任中仍能做出可审计决策"

---

## 🏛️ 一、政治制度分析

嘉靖朝的权力结构，不是"皇帝直接管六部"的简单直线，而是一个**高度分层、互相牵制、又被皇帝刻意打散的网络**。

### 权力层级

| 层级 | 机构 | 核心作用 |
|------|------|----------|
| **皇权中枢** | 皇帝 | 最高裁断、授权升级、否决重议 |
| **枢机层** | 内阁 + 司礼监 | 政策预处理 + 批红传达 |
| **职能层** | 六部 | 专业执行 |
| **监察层** | 锦衣卫/东厂 | 独立监察、越级纠偏 |
| **地方层** | 督抚/州县 | 基层执行、数据采集 |

### 核心机制

1. **信息分流** - 明奏/密奏/急奏分流
2. **决策预处理** - 内阁票拟形成备选方案
3. **执行分工** - 六部专业执行
4. **监察回路** - 厂卫独立审计
5. **越级纠偏** - 密奏直达皇帝

---

## 👥 二、Agent 角色设计

### 皇权层

| Agent ID | 角色 | 职责 | 触发条件 | 权限 |
|----------|------|------|----------|------|
| `emperor` | 皇帝 (嘉靖) | 最终裁断、授权升级、否决重议 | 收到票拟、朝议结论、监察急报 | 最高权限；可调用全部 Agent |

### 枢机层

| Agent ID | 角色 | 职责 | 触发条件 | 权限 |
|----------|------|------|----------|------|
| `neige_shoufu` | 内阁首辅 | 总体政策设计、整合意见、形成主票拟 | 重大任务立项、跨部协调 | 可向皇帝提交主方案；不可直接执行 |
| `neige_cifu` | 内阁次辅 | 复核首辅方案、提出备选票拟、风险补充 | 首辅发起会签、争议事项 | 可提交副方案；可要求六部补材料 |
| `silijian` | 司礼监秉笔 | 批红转令、流程调度、优先级重排 | 皇帝裁定后、紧急事项 | 可发布执行令、调整时限；不可改写原意 |

### 职能层（六部）

| Agent ID | 角色 | 职责 | 触发条件 |
|----------|------|------|----------|
| `libu` | 吏部尚书 | 官员任命、组织编制、人事调配 | 涉及干部、问责、升降调补 |
| `hubu` | 户部尚书 | 预算、税粮、资源分配、成本测算 | 涉及钱粮、预算、财政平衡 |
| `libu_ritual` | 礼部尚书 | 文书规范、对外叙事、仪式流程 | 涉及公告、外交、正式文告 |
| `bingbu` | 兵部尚书 | 安全、调度、应急、攻防编排 | 涉及安全事件、应急响应 |
| `xingbu` | 刑部尚书 | 合规审查、责任认定、流程合法性 | 涉及处罚、规则冲突、审计争议 |
| `gongbu` | 工部尚书 | 工程实施、系统集成、基础设施 | 涉及开发、部署、运维任务 |

### 监察层

| Agent ID | 角色 | 职责 | 触发条件 | 权限 |
|----------|------|------|----------|------|
| `jinyiwei` | 锦衣卫 | 独立监察、暗线核验、追踪异常 | 数据冲突、进度异常、疑似串谋 | 只读全局审计；可直接密奏皇帝 |
| `dongchang` | 东厂 | 流程监察、监控传达与执行偏差 | 司礼监链路堵塞、命令失真 | 可审计中间流转；可越级报告 |

### 地方层

| Agent ID | 角色 | 职责 | 触发条件 |
|----------|------|------|----------|
| `dufu` | 地方督抚 | 统筹区域任务、协调府县、汇总奏报 | 中央下旨、区域专项治理 |
| `zhouxian` | 地方州县 | 具体执行、数据采集、基层回报 | 接到督抚分派或部令 |

### 奏折中枢

| Agent ID | 角色 | 职责 | 触发条件 |
|----------|------|------|----------|
| `tongzhengsi` | 通政司 | 收文、编号、路由、归档、检索 | 任意奏折/密奏/部议进入系统 |

---

## 📋 三、奏折流转流程图

```text
[地方州县/督抚]
        |
        v
 [通政司 Agent]
        |
        +-------------------+
        |                   |
        v                   v
 [内阁次辅] --> [内阁首辅]   [锦衣卫/东厂密核]
        |           |
        |       形成票拟
        +-----<-----+
                |
                v
          [皇帝 Agent]
                |
          裁断 / 否决 / 复议
                |
                v
       [司礼监秉笔 Agent]
                |
          批红并下执行令
                |
     +----------+----------+----------+
     |          |          |          |
     v          v          v          v
 [六部尚书] [督抚 Agent] [厂卫监督] [朝议召集]
     |          |              |
     v          v              |
 [州县执行] --> [结果回奏] -----+
        \          /
         \        /
          v      v
         [通政司归档]
                |
                v
            [皇帝查阅]
```

---

## 🔄 四、核心工作流程

### 1. 奏折流转

```
地方/六部 → 通政司标准化 → 按主题分送 → 内阁 (明线) + 厂卫 (暗线)
```

- **明线**: 普通政务，走内阁票拟流程
- **暗线**: 敏感事项，锦衣卫密核并附"旁证卷宗"
- **急奏**: 直接送达司礼监，跳过常规流程

### 2. 票拟 - 批红流程

```
首辅主票拟 → 次辅副票拟 (可选) → 皇帝裁断 → 司礼监批红 → 执行令
```

**皇帝只看四要素:**
1. 问题定义
2. 备选方案
3. 代价评估
4. 政治风险

### 3. 朝议决策流程

```
礼部召集 → 六部立场书 → 内阁整合争点 → 皇帝定夺争点清单
```

**触发条件:**
- 跨部门任务 (>3 个部)
- 高风险决策
- 重大争议事项

### 4. 任务执行流程

```
司礼监执行令 → 六部拆解 → 督抚统筹 → 州县执行 → 结构化回报
```

**每一步产出:**
- 执行开始通知
- 中间进度报告
- 最终结果 + 证据包

### 5. 监察审计流程

```
锦衣卫 (结果真假) + 东厂 (流程失真) → 预警/冻结/密奏/追责建议
```

**关键设计:**
- 执行权与审计权分离
- 厂卫不直接修改任务
- 只发预警和追责建议

---

## ⚖️ 五、与 edict 三省六部制对比

| 维度 | edict (三省六部) | 大明王朝 1566 |
|------|-----------------|--------------|
| **模型来源** | 唐代理性官僚制 | 嘉靖朝权力网络 |
| **核心问题** | 怎么有序分工 | 怎么在不完全信任中决策 |
| **审核机制** | 门下省封驳 | 内阁复核 + 司礼监复核 + 厂卫监察 |
| **信息通道** | 单一明线 | 明线 + 暗线 (密奏) |
| **越级机制** | 无 | 锦衣卫/东厂可密奏皇帝 |
| **透明度** | 完全透明 | 承认灰度，设计暗线 |
| **适用场景** | 标准化任务流水线 | 冲突、拖延、信息失真、政治风险 |

**一句话概括:**
> edict 是流程编排系统；大明版是**权力网络操作系统**。

---

## 🛠️ 六、技术实现建议 (OpenClaw Skills)

### 1. Agent 分层架构

```
ming/
├── agents/
│   ├── emperor/              # 皇权层
│   │   └── SOUL.md
│   ├──枢机层/
│   │   ├── neige_shoufu/
│   │   ├── neige_cifu/
│   │   └── silijian/
│   ├── 职能层/
│   │   ├── libu/
│   │   ├── hubu/
│   │   ├── libu_ritual/
│   │   ├── bingbu/
│   │   ├── xingbu/
│   │   └── gongbu/
│   ├── 监察层/
│   │   ├── jinyiwei/
│   │   └── dongchang/
│   ├── 地方层/
│   │   ├── dufu/
│   │   └── zhouxian/
│   └── 奏折中枢/
│       └── tongzhengsi/
```

### 2. 权限矩阵

| From ↓ \\ To → | 皇帝 | 内阁 | 司礼监 | 六部 | 厂卫 | 地方 |
|---------------|------|------|--------|------|------|------|
| **皇帝** | - | ✅ 下旨 | ✅ 下旨 | ✅ 下旨 | ✅ 密令 | ✅ 下旨 |
| **内阁** | ✅ 票拟 | - | ✅ 票拟 | ✅ 会签 | ❌ | ❌ |
| **司礼监** | ✅ 请旨 | ❌ | - | ✅ 执行令 | ⚠️ 通知 | ✅ 执行令 |
| **六部** | ✅ 奏报 | ✅ 会签 | ✅ 请令 | ⚠️ 平行文 | ❌ | ✅ 部令 |
| **厂卫** | ✅ 密奏 | ❌ | ⚠️ 通知 | ❌ | ✅ 协作 | ❌ |
| **地方** | ✅ 奏折 | ✅ 奏报 | ✅ 请令 | ✅ 请令 | ❌ | ⚠️ 平行文 |

**图例:**
- ✅ 允许
- ❌ 禁止
- ⚠️ 需备案

### 3. Skills 配置

**皇帝 Agent:**
```json
{
  "skills": ["final_decision", "risk_balancer", "priority_override"]
}
```

**内阁 Agent:**
```json
{
  "skills": ["policy_design", "option_generation", "cross_dept_synthesis"]
}
```

**司礼监 Agent:**
```json
{
  "skills": ["instruction_compiler", "workflow_dispatch", "deadline_control"]
}
```

**六部 Agent:**
```json
{
  "skills": ["budgeting", "compliance_check", "engineering_executor", "hr_assignment"]
}
```

**厂卫 Agent:**
```json
{
  "skills": ["audit_trace", "anomaly_detection", "forensic_review"]
}
```

**地方 Agent:**
```json
{
  "skills": ["field_report", "task_execution", "evidence_packaging"]
}
```

### 4. 数据结构

#### Memorial (奏折)
```json
{
  "type": "Memorial",
  "id": "memorial-20260316-001",
  "source": "zhouxian_jiangning",
  "destination": "tongzhengsi",
  "security_level": "normal|secret|urgent",
  "content": {
    "subject": "事由",
    "body": "正文",
    "evidence": ["证据文件"],
    "request": "请示事项"
  },
  "timestamp": "2026-03-16T10:00:00+08:00"
}
```

#### Piaoni (票拟)
```json
{
  "type": "Piaoni",
  "id": "piaoni-20260316-001",
  "memorial_id": "memorial-20260316-001",
  "primary": {
    "方案名称": "主方案",
    "内容": "...",
    "代价": "成本评估",
    "风险": "政治风险"
  },
  "alternative": {
    "方案名称": "备选方案",
    "内容": "...",
    "异议": "次辅异议"
  }
}
```

#### RedRescript (批红)
```json
{
  "type": "RedRescript",
  "id": "red-20260316-001",
  "piaoni_id": "piaoni-20260316-001",
  "decision": "approved|rejected|revise",
  "executor": ["执行 Agent IDs"],
  "deadline": "2026-03-20T18:00:00+08:00",
  "immutable_fields": ["decision", "piaoni_id"],
  "emperor_note": "皇帝备注"
}
```

### 5. 状态机定义

```python
STATES = [
    "submitted",          # 奏折提交
    "registered",         # 通政司登记
    "cabinet_review",     # 内阁票拟
    "surveillance_check", # 厂卫密核 (可选)
    "imperial_decision",  # 皇帝裁断
    "red_rescript_issued",# 批红下发
    "ministry_execution", # 六部执行
    "local_execution",    # 地方执行
    "audit_pending",      # 监察审计
    "archived"            # 归档
]

VALID_TRANSITIONS = {
    "submitted": ["registered"],
    "registered": ["cabinet_review", "surveillance_check"],
    "cabinet_review": ["imperial_decision"],
    "surveillance_check": ["imperial_decision"],
    "imperial_decision": ["red_rescript_issued", "cabinet_review"],  # 可驳回重议
    "red_rescript_issued": ["ministry_execution"],
    "ministry_execution": ["local_execution", "audit_pending"],
    "local_execution": ["audit_pending", "archived"],
    "audit_pending": ["archived", "imperial_decision"],  # 重大问题可直达皇帝
    "archived": []
}
```

### 6. Ming-specific Skills

在 edict 现有技能生态之上，增加三类专属 skills:

| Skill | 作用 | 触发关键词 |
|-------|------|-----------|
| `memorial_router` | 判断走明奏/密奏/急奏/朝议 | "奏折", "上报", "密报" |
| `court_debate_moderator` | 组织朝议并输出争点摘要 | "朝议", "会审", "争议" |
| `palace_surveillance` | 审计司礼监与六部之间的命令失真 | "命令不符", "传达有误" |

---

## 📁 七、项目结构草案

```
ming/
├── README.md                    # 本文件
├── docs/
│   ├── architecture.md          # 架构设计
│   ├── memorial-flow.md         # 奏折流转详解
│   ├── agent-specs/             # 各 Agent 详细规格
│   └── screenshots/             # 看板截图
├── agents/
│   ├── emperor/
│   │   ├── SOUL.md              # 皇帝人格 + 权限
│   │   └── skills/
│   ├── neige_shoufu/
│   ├── neige_cifu/
│   ├── silijian/
│   ├── libu/
│   ├── hubu/
│   ├── libu_ritual/
│   ├── bingbu/
│   ├── xingbu/
│   ├── gongbu/
│   ├── jinyiwei/
│   ├── dongchang/
│   ├── dufu/
│   ├── zhouxian/
│   └── tongzhengsi/
├── scripts/
│   ├── memorial_router.py       # 奏折路由
│   ├── court_debate.py          # 朝议引擎
│   ├── palace_surveillance.py   # 监察审计
│   └── kanban_update.py         # 看板更新
├── dashboard/
│   ├── dashboard.html           # 军机处看板
│   └── server.py                # API 服务器
├── data/                        # 运行时数据 (gitignored)
│   ├── memorials/
│   ├── piaoni/
│   ├── red_rescripts/
│   └── audit_reports/
├── tests/
│   └── test_e2e_flow.py         # 端到端测试
├── install.sh                   # 一键安装脚本
└── LICENSE
```

---

## 🚀 八、下一步行动

### Phase 1 - 核心架构 (✅ 设计中)
- [ ] 完成 Agent SOUL.md 编写
- [ ] 实现奏折数据结构
- [ ] 实现状态机校验

### Phase 2 - 奏折流转
- [ ] 通政司 Agent 实现
- [ ] 内阁票拟流程
- [ ] 司礼监批红流程

### Phase 3 - 执行与监察
- [ ] 六部执行流程
- [ ] 厂卫监察流程
- [ ] 地方回奏流程

### Phase 4 - 看板与可视化
- [ ] 军机处看板 (类似 edict)
- [ ] 奏折时间线
- [ ] 监察报告归档

---

## 📚 参考资料

- 《大明王朝 1566》电视剧
- [edict 项目](https://github.com/cft0808/edict) - 三省六部制多 Agent 系统
- [agentskill.work - edict](https://agentskill.work/en/skills/cft0808/edict)

---

<p align="center">
  <strong>Made with 🏛️ for imperial AI governance</strong>
</p>
