# GEMINI.md — LLM Evaluation Project Context

## Mục đích Project

Repository này chứa các **LLM evaluation (evals)** sử dụng [promptfoo](https://promptfoo.dev) để đánh giá chất lượng prompt và model, tập trung vào **Google Gemini**.

## Stack

- **Eval framework**: promptfoo
- **Primary provider**: Google Gemini (via `google:` hoặc `vertex:`)
- **Language**: Tiếng Việt + English

## Cấu trúc thư mục

```
my-llm-tests/
├── GEMINI.md                          # File này — entry point
├── promptfooconfig.yaml               # Config eval chính
├── .agent/skills/
│   └── promptfoo-best-practices.md   # ← ĐỌC FILE NÀY cho mọi task liên quan đến promptfoo
├── prompts/                           # Prompt templates
├── tests/                             # Test data (CSV/YAML)
├── examples/                          # Ví dụ theo use-case
│   ├── gemini-quality-eval/
│   ├── safety-testing/
│   └── rag-eval/
└── scripts/                           # Custom scorers
```

## Skill Files

| Skill | Đường dẫn | Khi nào dùng |
|-------|-----------|--------------|
| Promptfoo Best Practices | `.agent/skills/promptfoo-best-practices.md` | Viết/sửa bất kỳ `promptfooconfig.yaml` nào |

## Quy tắc bắt buộc

1. **Luôn đọc** `.agent/skills/promptfoo-best-practices.md` trước khi tạo hoặc sửa bất kỳ eval config nào.
2. **Biến môi trường**: Không hardcode API key — dùng `GOOGLE_API_KEY`.
3. **Provider label**: Luôn đặt `label` cho từng provider khi so sánh nhiều model.
4. **Assertions**: Không chỉ dùng `icontains` — kết hợp `llm-rubric`, `answer-relevance`, `javascript`.
5. **Test description**: Mỗi test case phải có `description`.
6. **Judge model**: Dùng `google:gemini-2.0-flash` làm judge (tiết kiệm cost).

## Lệnh thường dùng

```bash
export GOOGLE_API_KEY=<your-key>
promptfoo eval
promptfoo view
promptfoo eval --filter-first-n 1  # Smoke test (chạy 1 case)
promptfoo eval --max-concurrency 10  # Chạy nhanh hơn
```
