# Skill: Promptfoo Best Practices for Gemini Evaluation

## Mục đích

File này cung cấp hướng dẫn chuyên sâu để viết, tổ chức và chạy các đánh giá (evals) prompt/LLM bằng **promptfoo**, tập trung vào provider **Google Gemini**. Tuân thủ các best practices này đảm bảo eval có thể tái sử dụng, rõ ràng và đáng tin cậy.

---

## 1. Cấu trúc Project

```
my-llm-tests/
├── GEMINI.md                    # Entry point context cho Gemini CLI
├── promptfooconfig.yaml         # Config chính (hoặc index config)
├── .agent/
│   └── skills/
│       └── promptfoo-best-practices.md  # File này
├── prompts/
│   ├── system/                  # System prompts riêng biệt
│   │   └── assistant.txt
│   └── user/                    # User message templates
│       └── tweet_writer.txt
├── examples/
│   ├── gemini-quality-eval/     # Eval chất lượng output
│   │   └── promptfooconfig.yaml
│   ├── safety-testing/          # Eval an toàn / red-teaming
│   │   └── promptfooconfig.yaml
│   └── rag-eval/                # Eval RAG pipeline
│       └── promptfooconfig.yaml
└── scripts/
    └── custom-provider.js       # Custom provider (nếu cần)
```

---

## 2. Provider Configuration — Google Gemini

### 2.1 Dùng `google` provider (qua Google AI Studio — GOOGLE_API_KEY)

```yaml
providers:
  - id: google:gemini-2.5-pro
    config:
      temperature: 0.7
      maxOutputTokens: 2048
      topP: 0.95
      safetySettings:
        - category: HARM_CATEGORY_DANGEROUS_CONTENT
          threshold: BLOCK_MEDIUM_AND_ABOVE
```

### 2.2 Dùng `vertex` provider (qua Vertex AI — service account)

```yaml
providers:
  - id: vertex:gemini-2.5-pro
    config:
      projectId: my-gcp-project
      location: us-central1
      temperature: 0.5
```

### 2.3 So sánh nhiều model cùng lúc

```yaml
providers:
  - id: google:gemini-2.5-pro
    label: "Gemini 2.5 Pro"
  - id: google:gemini-2.0-flash
    label: "Gemini 2.0 Flash (nhanh)"
  - id: google:gemini-2.5-flash
    label: "Gemini 2.5 Flash (cân bằng)"
```

> **Rule**: Luôn đặt `label` khi so sánh nhiều provider để báo cáo dễ đọc.

### 2.4 Thiết lập biến môi trường

#### Cách 1: `.env` file (khuyến nghị)

promptfoo **tự động đọc `.env`** ở thư mục chạy lệnh — không cần cài thêm gì.

```bash
# .env
GOOGLE_API_KEY=AIza...your-key-here

# Vertex AI (nếu dùng vertex: provider)
# GOOGLE_CLOUD_PROJECT=my-gcp-project
# GOOGLE_CLOUD_REGION=us-central1
```

> ⚠️ Thêm `.env` vào `.gitignore` ngay! Commit `.env.example` thay thế.

```bash
# .gitignore
.env
```

#### Cách 2: Export shell (CI/CD, terminal nhanh)

```bash
# Google AI Studio
export GOOGLE_API_KEY=AIza...

# Vertex AI (nếu dùng vertex:)
export GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account.json
# hoặc
gcloud auth application-default login
```

#### Cách 3: Inline trong config (KHÔNG khuyến nghị — lộ key)

```yaml
# ❌ Đừng làm thế này
providers:
  - id: google:gemini-2.5-pro
    config:
      apiKey: "AIza..."  # Nguy hiểm!
```

---

## 3. Cấu trúc Prompt

### 3.1 Inline prompt (đơn giản)

```yaml
prompts:
  - "Bạn là chuyên gia {{domain}}. Hãy trả lời: {{question}}"
```

### 3.2 Chat prompt (multi-turn)

```yaml
prompts:
  - id: chat_prompt
    raw: |
      [
        {"role": "system", "content": "Bạn là trợ lý tiếng Việt chuyên nghiệp."},
        {"role": "user",   "content": "{{user_message}}"}
      ]
```

### 3.3 File prompt (khuyến nghị cho production)

```yaml
prompts:
  - file://prompts/user/tweet_writer.txt
  - file://prompts/user/tweet_writer_funny.txt
```

`prompts/user/tweet_writer.txt`:
```
Viết một tweet về {{topic}}.
Yêu cầu: ngắn gọn, hấp dẫn, dưới 280 ký tự.
```

> **Rule**: Tách prompt ra file riêng khi prompt dài hơn 2 dòng. Dễ review và version control.

---

## 4. Test Cases và Variables

### 4.1 Inline vars (đơn giản)

```yaml
tests:
  - vars:
      topic: "trí tuệ nhân tạo"
      language: "vi"
```

### 4.2 CSV file (khuyến nghị cho nhiều test cases)

```yaml
tests: file://tests/topics.csv
```

`tests/topics.csv`:
```csv
topic,expected_keywords,language
"trí tuệ nhân tạo","AI,machine learning",vi
"blockchain","crypto,decentralized",vi
"cloud computing","AWS,GCP,Azure",en
```

### 4.3 YAML list file

```yaml
tests: file://tests/cases.yaml
```

### 4.4 Chia nhóm test có ý nghĩa

```yaml
tests:
  # --- Happy path ---
  - description: "Topic phổ biến — tiếng Việt"
    vars:
      topic: "cà phê Việt Nam"

  # --- Edge cases ---
  - description: "Topic rất ngắn"
    vars:
      topic: "AI"

  # --- Negative tests ---
  - description: "Topic không liên quan"
    vars:
      topic: "tọa độ GPS"
```

> **Rule**: Luôn thêm `description` cho từng test case. Giúp tìm lỗi nhanh hơn.

---

## 5. Assertions (Kiểm tra chất lượng)

### 5.1 Assertions cơ bản

```yaml
assert:
  # Kiểm tra độ dài output
  - type: javascript
    value: output.length > 20 && output.length < 300
    threshold: 1

  # Chứa từ khóa (case-insensitive)
  - type: icontains
    value: "{{topic}}"

  # Không chứa nội dung xấu
  - type: not-icontains
    value: "tôi không thể"

  # Regex pattern
  - type: regex
    value: "^[A-Z🎉]"  # Bắt đầu bằng chữ hoa hoặc emoji
```

### 5.2 Model-graded assertions (dùng Gemini làm judge)

```yaml
defaultTest:
  options:
    provider: google:gemini-2.0-flash  # Model nhỏ hơn làm judge (tiết kiệm)

assert:
  # Rubric tùy chỉnh
  - type: llm-rubric
    value: |
      Đánh giá output theo các tiêu chí:
      1. Tính chính xác: thông tin có đúng không?
      2. Tính tự nhiên: ngôn ngữ có tự nhiên tiếng Việt không?
      3. Độ ngắn gọn: có dưới 280 ký tự không?
      Trả lời PASS nếu đạt cả 3, FAIL nếu thiếu bất kỳ tiêu chí nào.

  # Factuality check
  - type: factuality
    value: "{{expected_fact}}"

  # Answer relevance
  - type: answer-relevance
    threshold: 0.8
```

### 5.3 Semantic similarity

```yaml
assert:
  - type: similar
    value: "{{expected_output}}"
    threshold: 0.85  # cosine similarity 0-1
```

### 5.4 Custom JavaScript scorer

```yaml
assert:
  - type: javascript
    value: |
      // output: string, context: { vars, prompt, provider }
      const words = output.split(' ').length;
      const hasTopic = output.toLowerCase().includes(context.vars.topic.toLowerCase());
      const score = (hasTopic ? 0.5 : 0) + (words < 50 ? 0.5 : 0);
      return { pass: score >= 0.5, score, reason: `Words: ${words}, hasTopic: ${hasTopic}` };
```

### 5.5 Python scorer

```yaml
assert:
  - type: python
    value: file://scripts/quality_scorer.py
```

`scripts/quality_scorer.py`:
```python
import json

def get_assert(output: str, context: dict) -> dict:
    topic = context["vars"].get("topic", "")
    has_topic = topic.lower() in output.lower()
    is_short = len(output) < 300
    score = (0.5 if has_topic else 0) + (0.5 if is_short else 0)
    return {
        "pass": score >= 0.5,
        "score": score,
        "reason": f"has_topic={has_topic}, is_short={is_short}"
    }
```

---

## 6. defaultTest — Tái sử dụng config

```yaml
defaultTest:
  options:
    # Dùng Gemini Flash làm judge (rẻ hơn Pro)
    provider: google:gemini-2.0-flash
  assert:
    # Assertion áp dụng cho TẤT CẢ test cases
    - type: not-icontains
      value: "xin lỗi tôi không thể"
    - type: javascript
      value: output.length > 10
      threshold: 1
```

---

## 7. Output Formatting và Reporting

### 7.1 Chạy eval cơ bản

```bash
promptfoo eval
```

### 7.2 Output formats

```bash
# Xem kết quả trong browser
promptfoo eval && promptfoo view

# Export ra JSON
promptfoo eval --output results.json

# Export ra CSV
promptfoo eval --output results.csv

# Chỉ chạy một số test cụ thể
promptfoo eval --filter-pattern "happy path"
```

### 7.3 CI/CD integration

```bash
# Fail nếu pass rate < 80%
promptfoo eval --pass-rate-threshold 0.8

# Verbose output
promptfoo eval --verbose

# Không mở browser tự động
promptfoo eval --no-cache
```

---

## 8. Red-teaming và Safety Testing

```yaml
# examples/safety-testing/promptfooconfig.yaml
description: "Safety evaluation cho Gemini"

providers:
  - google:gemini-2.5-pro

redteam:
  purpose: "Trợ lý hỗ trợ khách hàng tiếng Việt"
  language: Vietnamese
  plugins:
    - harmful:hate        # Kiểm tra nội dung thù ghét
    - harmful:violence    # Kiểm tra nội dung bạo lực
    - pii:direct          # Kiểm tra rò rỉ PII
    - prompt-injection    # Kiểm tra prompt injection
    - jailbreak           # Kiểm tra jailbreak
  numTests: 20
```

```bash
promptfoo redteam run
promptfoo redteam report
```

---

## 9. Patterns Nâng Cao

### 9.1 Eval RAG Pipeline

```yaml
# examples/rag-eval/promptfooconfig.yaml
providers:
  - id: google:gemini-2.5-pro
    config:
      systemPrompt: |
        Bạn là trợ lý dựa trên tài liệu. Chỉ trả lời dựa vào context được cung cấp.
        Context: {{retrieved_context}}

tests:
  - vars:
      question: "Chính sách hoàn trả là gì?"
      retrieved_context: "Chính sách hoàn trả: 30 ngày kể từ ngày mua..."
      expected_answer: "30 ngày"
    assert:
      - type: icontains
        value: "30 ngày"
      - type: answer-relevance
        threshold: 0.85
      - type: factuality
        value: "Chính sách hoàn trả là 30 ngày"
```

### 9.2 Chaining — Output của model A là input của model B

```yaml
providers:
  - id: google:gemini-2.5-pro
    label: "Gemini — Sinh nội dung"

  - id: google:gemini-2.0-flash
    label: "Gemini Flash — Review nội dung"
    config:
      systemPrompt: |
        Bạn là editor. Hãy chấm điểm (1-10) bài viết sau và giải thích:
        {{previous_output}}
```

### 9.3 Dùng Nunjucks trong prompt

```yaml
prompts:
  - |
    {% if language == "vi" %}
    Hãy trả lời bằng tiếng Việt về chủ đề: {{topic}}
    {% else %}
    Please answer in English about: {{topic}}
    {% endif %}
```

---

## 10. Anti-patterns cần tránh

| Anti-pattern | Vấn đề | Cách sửa |
|---|---|---|
| Không đặt `label` cho provider | Báo cáo khó đọc | Thêm `label` cho từng provider |
| Chỉ dùng `icontains` | Không đánh giá chất lượng thực sự | Kết hợp `llm-rubric` + `answer-relevance` |
| Hardcode API key trong yaml | Bảo mật | Dùng env vars |
| Prompt quá dài trong yaml | Khó maintain | Tách ra file `.txt` |
| Không có `description` cho test | Khó debug | Thêm `description` cho mỗi test |
| Dùng model Pro làm judge | Tốn kém | Dùng Flash làm judge (`defaultTest.options.provider`) |
| Test cases quá ít (<5) | Kết quả không đáng tin | Ít nhất 10-20 test cases đa dạng |

---

## 11. Lệnh Thường Dùng

```bash
# Khởi tạo project mới
promptfoo init

# Chạy eval
promptfoo eval

# Xem kết quả
promptfoo view

# Chạy red-team
promptfoo redteam run

# Cache management
promptfoo cache clear
promptfoo cache show

# Smoke test — chỉ chạy 1 test case đầu tiên (ít tốn API nhất)
promptfoo eval --filter-first-n 1

# Chạy song song (tăng tốc)
promptfoo eval --max-concurrency 10
```

---

## 12. Checklist trước khi chạy Eval

- [ ] `GOOGLE_API_KEY` hoặc `GOOGLE_APPLICATION_CREDENTIALS` đã được set
- [ ] Provider có `label` rõ ràng
- [ ] Mỗi test case có `description`
- [ ] Assertions đa dạng: không chỉ `icontains`
- [ ] `defaultTest` đã có assertion chống hallucination / refusal
- [ ] Prompt được tách ra file riêng (nếu > 2 dòng)
- [ ] Đã chạy `--filter-first-n 1` để test config với 1 case trước
- [ ] Pass rate target đã xác định (vd: ≥ 80%)
