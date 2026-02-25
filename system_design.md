# 技术设计文档：一生一题 AI 本科毕设题目生成器（后端）

## 1. 文档信息
- 对应PRD：`PRD_一生一题AI本科毕设题目生成器.md`
- 版本：v1.0
- 日期：2026-02-18
- 读者：后端工程师、算法工程师、数据工程师、测试工程师、运维工程师

---

## 2. 设计目标与非目标

### 2.1 目标
1. 提供可扩展的题目生成后端服务，覆盖 CV/NLP/LLM/多模态方向；
2. 以“双门控”保障质量：先可行性，再真实性；
3. 提供“一生一题”唯一性控制，降低题目重复；
4. 所有结论可追溯（证据链、评分明细、规则命中记录）；
5. 支持配置化阈值与策略，便于后期快速迭代。

### 2.2 非目标
1. 不包含前端页面；
2. 不实现教务系统深度集成；
3. 不实现自动全文开题报告生成（仅预留扩展点）。

---

## 3. 总体架构

### 3.1 架构风格
采用“同步API + 异步任务流”的混合架构：
- API层负责接入、查询、重生成触发；
- 编排层负责长链路（检索、生成、双校验、去重、归档）；
- 检索层提供混合召回（向量 + 关键词）；
- 数据层负责结构化存储与审计日志。

### 3.2 逻辑组件
1. **Gateway/API Service（FastAPI）**
   - 鉴权、参数校验、请求路由、幂等控制。
2. **Orchestrator（Celery/Prefect）**
   - 执行状态机：`DRAFT -> FEASIBLE? -> AUTHENTIC? -> UNIQUE? -> PUBLISHED`。
3. **Topic Generator**
   - 检索增强生成（RAG）；
   - 结构化模板约束输出。
4. **Feasibility Validator（Gate-1）**
   - 数据/模型/算力/周期/评测五维评分。
5. **Authenticity Validator（Gate-2）**
   - 实体证据校验、断言覆盖率、冲突检测、反幻觉规则。
6. **Uniqueness Engine**
   - 题目指纹 + 向量相似度去重 + 自动改写。
7. **Knowledge Ingestion Pipeline**
   - 数据集、模型、论文、代码仓定时采集与规范化。
8. **Storage**
   - PostgreSQL：业务主库；
   - Vector DB（Milvus/pgvector）：语义检索；
   - Object Storage（可选）：原始证据快照。
9. **Observability**
   - Prometheus + Grafana + OpenTelemetry + 集中日志。

### 3.3 外部依赖
- 大模型推理服务（内部或第三方）；
- 公开知识源（HF/Kaggle/OpenML/arXiv/Papers with Code/GitHub）；
- 可选缓存（Redis）。

---

## 4. 技术选型

### 4.1 后端
- 语言：Python 3.11+
- Web框架：FastAPI
- ORM：SQLAlchemy 2.x + Alembic
- 异步任务：Celery + Redis（或 Prefect）

### 4.2 检索与存储
- 主库：PostgreSQL 16
- 向量检索：Milvus（或 PostgreSQL + pgvector）
- 关键词检索：OpenSearch（或 PostgreSQL FTS，MVP可选）

### 4.3 模型与规则
- 生成模型：通用LLM（支持函数调用/JSON schema约束）
- 校验模型：轻量NLI/事实核验模型 + 规则引擎
- 规则引擎：配置化 YAML（阈值、黑白名单、来源优先级）

---

## 5. 核心流程与状态机

### 5.1 生成主流程
1. 接收 `student_profile + constraints`；
2. 场景检索与候选问题构造；
3. RAG生成题目草案（结构化JSON）；
4. Gate-1 可行性评分；
5. Gate-2 真实性评分；
6. 唯一性检查；
7. 通过则发布，失败则按策略重生成（最多3次）；
8. 归档全链路日志与证据。

### 5.2 状态定义
- `CREATED`：请求已创建
- `GENERATING`：生成中
- `FEASIBILITY_FAILED`
- `AUTHENTICITY_FAILED`
- `UNIQUENESS_FAILED`
- `PUBLISHED`
- `MANUAL_REVIEW_REQUIRED`

### 5.3 重试策略
- 每个Gate失败触发定向修复：
  - Gate-1：降低复杂度、替换数据/模型、缩小问题范围；
  - Gate-2：替换不可证实实体、补充证据、消除冲突断言；
  - Uniqueness：切换子场景/数据域/目标用户。
- 最大自动重试次数：3
- 超限转人工：`MANUAL_REVIEW_REQUIRED`

---

## 6. API 详细设计（MVP）

## 6.1 统一约定
- Base URL：`/api/v1`
- 认证：`Authorization: Bearer <token>`（MVP可先支持内部token）
- Content-Type：`application/json`
- 幂等键：`Idempotency-Key`（可选）

## 6.2 POST /topics/generate
### 请求体
```json
{
  "student_profile": {
    "student_id": "S20260001",
    "grade": "senior",
    "skills": {
      "python": 4,
      "math": 3,
      "ml": 3
    },
    "resource": {
      "gpu_type": "RTX4060",
      "gpu_count": 1,
      "max_train_hours_per_week": 12
    },
    "time_budget_weeks": 16
  },
  "constraints": {
    "tracks": ["cv", "nlp", "llm"],
    "allow_data_collection": true,
    "privacy_level": "medium",
    "license_preference": ["apache-2.0", "mit", "cc-by-4.0"]
  },
  "interest_scenarios": ["校园学习", "公共交通", "无障碍"]
}
```

### 返回体
```json
{
  "request_id": "req_01J...",
  "topic_id": "top_01J...",
  "status": "PUBLISHED",
  "topic": {
    "title": "...",
    "track": "llm",
    "problem_statement": "...",
    "innovation": "..."
  },
  "scores": {
    "feasibility_score": 82,
    "authenticity_score": 88,
    "uniqueness_score": 0.21
  },
  "reports": {
    "feasibility_report_id": "fr_...",
    "authenticity_report_id": "ar_..."
  },
  "version": 1,
  "created_at": "2026-02-18T10:00:00Z"
}
```

### 错误码
- `400100` 参数缺失/格式错误
- `409100` 幂等冲突
- `422101` Gate-1失败且重试耗尽
- `422102` Gate-2失败且重试耗尽
- `422103` 唯一性失败且重试耗尽
- `500100` 内部错误

## 6.3 GET /topics/{topic_id}
- 返回题目详情、评分、状态、版本、生成记录摘要。

## 6.4 POST /topics/{topic_id}/regenerate
- 支持覆盖约束（如换赛道、降算力目标），创建新版本。

## 6.5 GET /topics/{topic_id}/evidence
- 返回证据清单、来源等级、命中断言、冲突项。

## 6.6 POST /topics/check-uniqueness
- 输入候选题目文本，返回相似度、冲突题目列表、改写建议。

---

## 7. 数据库设计（PostgreSQL）

## 7.1 ER 关系（简述）
- `student_profiles` 1:N `topic_requests`
- `topic_requests` 1:N `topic_versions`
- `topic_versions` 1:1 `feasibility_reports`
- `topic_versions` 1:1 `authenticity_reports`
- `topic_versions` 1:N `topic_evidence_links`
- `topic_versions` 1:N `generation_logs`

## 7.2 DDL（核心表）
```sql
CREATE TABLE student_profiles (
  id BIGSERIAL PRIMARY KEY,
  student_id VARCHAR(64) NOT NULL UNIQUE,
  grade VARCHAR(32) NOT NULL,
  skills JSONB NOT NULL,
  resource JSONB NOT NULL,
  time_budget_weeks INT NOT NULL CHECK (time_budget_weeks > 0),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE topic_requests (
  id BIGSERIAL PRIMARY KEY,
  request_id VARCHAR(64) NOT NULL UNIQUE,
  student_profile_id BIGINT NOT NULL REFERENCES student_profiles(id),
  constraints JSONB NOT NULL,
  interest_scenarios JSONB NOT NULL,
  status VARCHAR(32) NOT NULL,
  retry_count INT NOT NULL DEFAULT 0,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE topic_versions (
  id BIGSERIAL PRIMARY KEY,
  topic_id VARCHAR(64) NOT NULL,
  request_id VARCHAR(64) NOT NULL REFERENCES topic_requests(request_id),
  version INT NOT NULL,
  title TEXT NOT NULL,
  track VARCHAR(32) NOT NULL,
  problem_statement TEXT NOT NULL,
  innovation TEXT NOT NULL,
  data_plan JSONB NOT NULL,
  method_plan JSONB NOT NULL,
  eval_plan JSONB NOT NULL,
  execution_plan JSONB NOT NULL,
  topic_fingerprint VARCHAR(128) NOT NULL,
  status VARCHAR(32) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE(topic_id, version)
);

CREATE TABLE knowledge_evidences (
  id BIGSERIAL PRIMARY KEY,
  evidence_id VARCHAR(64) NOT NULL UNIQUE,
  entity_type VARCHAR(32) NOT NULL,  -- dataset/model/paper/repo/tool
  entity_name TEXT NOT NULL,
  source_name VARCHAR(64) NOT NULL,
  source_url TEXT NOT NULL,
  license VARCHAR(64),
  metadata JSONB NOT NULL,
  trust_level CHAR(1) NOT NULL CHECK (trust_level IN ('A','B','C')),
  updated_at_source TIMESTAMPTZ,
  ingested_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE feasibility_reports (
  id BIGSERIAL PRIMARY KEY,
  report_id VARCHAR(64) NOT NULL UNIQUE,
  topic_version_id BIGINT NOT NULL REFERENCES topic_versions(id),
  score NUMERIC(5,2) NOT NULL,
  dimension_scores JSONB NOT NULL,
  failed_reasons JSONB NOT NULL,
  suggestions JSONB NOT NULL,
  passed BOOLEAN NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE authenticity_reports (
  id BIGSERIAL PRIMARY KEY,
  report_id VARCHAR(64) NOT NULL UNIQUE,
  topic_version_id BIGINT NOT NULL REFERENCES topic_versions(id),
  score NUMERIC(5,2) NOT NULL,
  evidence_coverage NUMERIC(5,2) NOT NULL,
  conflicts JSONB NOT NULL,
  hallucination_flags JSONB NOT NULL,
  passed BOOLEAN NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE topic_evidence_links (
  id BIGSERIAL PRIMARY KEY,
  topic_version_id BIGINT NOT NULL REFERENCES topic_versions(id),
  evidence_id VARCHAR(64) NOT NULL REFERENCES knowledge_evidences(evidence_id),
  claim_type VARCHAR(64) NOT NULL,
  confidence NUMERIC(5,2) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE generation_logs (
  id BIGSERIAL PRIMARY KEY,
  request_id VARCHAR(64) NOT NULL,
  topic_version_id BIGINT,
  stage VARCHAR(64) NOT NULL,
  event_type VARCHAR(64) NOT NULL,
  payload JSONB NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_topic_versions_fingerprint ON topic_versions(topic_fingerprint);
CREATE INDEX idx_knowledge_evidences_entity ON knowledge_evidences(entity_type, entity_name);
CREATE INDEX idx_generation_logs_request ON generation_logs(request_id, stage);
```

---

## 8. 向量检索与知识入库设计

### 8.1 向量索引对象
- `scenario_problem_embedding`
- `evidence_embedding`（数据集简介、模型卡片、论文摘要、repo readme）
- `historical_topic_embedding`

### 8.2 入库Pipeline
1. Source Fetcher：增量拉取（按更新时间）；
2. Normalizer：统一字段与许可证规范；
3. Deduplicator：URL + 名称 + 哈希去重；
4. Embedding：文本切片并向量化；
5. Upsert：写主库与向量库；
6. Quality Tagger：打可信等级与新鲜度标签。

### 8.3 更新策略
- 高频源：每日增量；
- 低频源：每周全量校验；
- 过期策略：超过N天未验证标记为“stale”，降低权重。

---

## 9. 核心算法设计

## 9.1 可行性评分（Gate-1）
### 评分公式
- 总分：
  - `score = 0.25*data + 0.25*model + 0.20*compute + 0.20*timeline + 0.10*evaluation`
- 通过条件：
  - `score >= 75`
  - 且 `data >= 60`, `model >= 60`, `compute >= 50`

### 伪代码
```python
def validate_feasibility(topic, profile, evidence):
    data = score_data_availability(topic.data_plan, evidence)
    model = score_model_reproducibility(topic.method_plan, evidence)
    compute = score_compute_budget(topic.method_plan, profile.resource)
    timeline = score_timeline(topic.execution_plan, profile.time_budget_weeks)
    evaluation = score_eval_executability(topic.eval_plan)

    score = 0.25*data + 0.25*model + 0.20*compute + 0.20*timeline + 0.10*evaluation

    hard_fail = (data < 60) or (model < 60) or (compute < 50)
    passed = (score >= 75) and (not hard_fail)

    return {
        "score": round(score, 2),
        "dimension_scores": {
            "data": data,
            "model": model,
            "compute": compute,
            "timeline": timeline,
            "evaluation": evaluation
        },
        "passed": passed,
        "failed_reasons": build_feasibility_reasons(...),
        "suggestions": build_feasibility_suggestions(...)
    }
```

## 9.2 真实性评分（Gate-2）
### 评分公式
- 总分：
  - `score = 0.35*entity_verified + 0.35*claim_coverage + 0.20*consistency + 0.10*source_trust`
- 通过条件：
  - `score >= 80`
  - 且 `claim_coverage >= 70`
  - 且 `hallucination_flags` 为空或均为低风险。

### 伪代码
```python
def validate_authenticity(topic, evidence_pack):
    entities = extract_key_entities(topic)
    entity_verified = calc_entity_verification_rate(entities, evidence_pack)
    claim_coverage = calc_claim_coverage(topic, evidence_pack)
    consistency = check_cross_source_consistency(topic, evidence_pack)
    source_trust = weighted_source_trust(evidence_pack)

    hallucination_flags = detect_hallucinations(topic, evidence_pack)
    score = 0.35*entity_verified + 0.35*claim_coverage + 0.20*consistency + 0.10*source_trust

    passed = (score >= 80) and (claim_coverage >= 70) and is_low_risk(hallucination_flags)

    return {
        "score": round(score, 2),
        "evidence_coverage": round(claim_coverage, 2),
        "conflicts": find_conflicts(...),
        "hallucination_flags": hallucination_flags,
        "passed": passed
    }
```

## 9.3 唯一性判定
### 策略
1. 规则指纹判重（标题关键词、任务类型、数据域、用户群）；
2. 语义相似度判重（embedding cosine）；
3. 双阈值：
   - `sim >= 0.85`：拒绝并改写；
   - `0.75 <= sim < 0.85`：人工确认或自动轻改写；
   - `< 0.75`：通过。

### 伪代码
```python
def check_uniqueness(candidate, historical_embeddings):
    sim = max_cosine_similarity(candidate.embedding, historical_embeddings)
    if sim >= 0.85:
        return {"passed": False, "action": "rewrite_strong", "similarity": sim}
    if sim >= 0.75:
        return {"passed": False, "action": "rewrite_light", "similarity": sim}
    return {"passed": True, "action": "publish", "similarity": sim}
```

---

## 10. Prompt与结构化生成约束

### 10.1 生成输出Schema（关键字段）
```json
{
  "title": "string",
  "track": "cv|nlp|llm|multimodal",
  "problem_statement": "string",
  "target_users": ["string"],
  "data_plan": {
    "datasets": [{"name": "string", "source_url": "string", "license": "string"}],
    "collection_plan": "string"
  },
  "method_plan": {
    "baseline": [{"name": "string", "evidence_ref": "string"}],
    "improvements": ["string"]
  },
  "eval_plan": {
    "metrics": ["string"],
    "baselines": ["string"],
    "ablation": ["string"]
  },
  "execution_plan": [{"week": 1, "goal": "string"}],
  "risks": ["string"]
}
```

### 10.2 约束规则
- 强制JSON schema校验，不合格即重生成；
- 关键字段必须绑定证据引用ID；
- 禁止出现未知实体占位符（如“某公开数据集”）。

---

## 11. 安全、隐私与合规
1. 隐私最小化：仅存必要学生信息；
2. 敏感字段加密：`student_id` 可做可逆/不可逆脱敏（按学校要求）；
3. 审计日志：关键决策日志不可篡改（追加写）；
4. 许可证合规：输出题目时给出数据与模型许可证提醒；
5. 访问控制：管理员/教师/服务账号分级权限。

---

## 12. 可观测性与运维

### 12.1 指标
- `topic_generate_latency_ms`（P50/P95）
- `gate1_pass_rate`, `gate2_pass_rate`
- `hallucination_detect_rate`
- `duplicate_reject_rate`
- `manual_review_rate`

### 12.2 日志
- 请求日志：输入摘要、幂等键、耗时；
- 决策日志：评分明细、规则命中；
- 外部依赖日志：检索源状态、超时、重试。

### 12.3 告警
- Gate-2通过率突降；
- 外部证据源连续不可用；
- 重试率超过阈值；
- API错误率>1%。

---

## 13. 部署与容量规划

### 13.1 部署拓扑（建议）
- `api-service` × N
- `orchestrator-worker` × M
- `postgres` 主从
- `redis`
- `vector-db`
- `opensearch`（可选）

### 13.2 容量估算（MVP）
- 日请求量：1,000 ~ 5,000
- 并发生成：20~50
- 证据条目：10万级
- 历史题目：5万级

### 13.3 扩缩容策略
- API与Worker水平扩容；
- 生成任务队列按优先级分层（普通/重试/人工复核）；
- 向量检索分片或按学院维度分桶。

---

## 14. 测试策略

### 14.1 单元测试
- 评分函数边界值测试；
- 规则引擎命中测试；
- JSON schema校验测试。

### 14.2 集成测试
- 全链路：生成->Gate-1->Gate-2->去重->发布；
- 外部依赖故障注入（超时、空结果、脏数据）。

### 14.3 回归与质量集
- 固定评测集（已知可行/不可行/幻觉样本）；
- 每次模型或规则升级做A/B对比。

### 14.4 验收测试
- 按PRD验收指标执行：重复率、真实性通过率、P95时延、可用性。

---

## 15. 版本规划与实施步骤
1. Sprint 1：数据模型与基础API；
2. Sprint 2：RAG生成与结构化输出；
3. Sprint 3：Gate-1可行性引擎；
4. Sprint 4：Gate-2真实性引擎；
5. Sprint 5：唯一性引擎与改写策略；
6. Sprint 6：可观测性、压测、上线。

---

## 16. 风险清单与技术应对
1. **高风险：外部知识源波动**
   - 应对：多源冗余+本地缓存+过期降权。
2. **高风险：模型幻觉漏检**
   - 应对：规则白/黑名单 + 证据覆盖硬阈值 + 人工抽检回灌。
3. **中风险：去重过严导致创新不足**
   - 应对：双阈值策略 + 轻/重改写分级。
4. **中风险：任务链路时延偏高**
   - 应对：并行检索、结果缓存、分级超时。

---

## 17. 开发规范（建议）
- 代码结构：
  - `app/api`
  - `app/services`
  - `app/validators`
  - `app/repositories`
  - `app/workers`
  - `app/config`
- 规范：
  - `ruff + mypy + pytest`
  - `pre-commit` 强制检查
  - OpenAPI 文档自动导出

---

## 18. 附录

### 18.1 配置示例（YAML）
```yaml
thresholds:
  feasibility_pass: 75
  authenticity_pass: 80
  claim_coverage_min: 70
  uniqueness_reject: 0.85
  uniqueness_warn: 0.75
retry:
  max_auto_retry: 3
  backoff_seconds: [1, 3, 8]
source_priority:
  - official
  - curated
  - community
```

### 18.2 决策追踪字段（建议）
- `request_id`
- `topic_id`
- `version`
- `stage`
- `input_hash`
- `prompt_hash`
- `evidence_ids`
- `rule_hits`
- `score_breakdown`
- `final_decision`
