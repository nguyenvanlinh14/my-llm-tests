# My LLM Tests — Gemini Evaluation Suite

Bộ đánh giá prompt và model LLM sử dụng **[promptfoo](https://promptfoo.dev)**, tập trung vào **Google Gemini**.

## Quick Start

```bash
# 1. Set API key
export GOOGLE_API_KEY=AIza...

# 2. Smoke test — chạy 1 case đầu tiên
promptfoo eval --filter-first-n 1

# 3. Chạy eval chính
promptfoo eval

# 4. Xem kết quả trong browser
promptfoo view
```

## Cấu trúc Project

```
my-llm-tests/
├── GEMINI.md                          # Context entry point cho Gemini CLI
├── promptfooconfig.yaml               # Eval config chính
├── .agent/skills/
│   └── promptfoo-best-practices.md   # Skill file — best practices đầy đủ
└── examples/
    ├── gemini-quality-eval/           # Đánh giá chất lượng output
    ├── safety-testing/                # Red-team & safety testing
    └── rag-eval/                      # Đánh giá RAG pipeline
```

## Chạy Examples

```bash
# Quality eval
promptfoo eval --config examples/gemini-quality-eval/promptfooconfig.yaml

# Safety testing
promptfoo eval --config examples/safety-testing/promptfooconfig.yaml

# RAG eval
promptfoo eval --config examples/rag-eval/promptfooconfig.yaml

# Red-team (cần GOOGLE_API_KEY)
promptfoo redteam run --config examples/safety-testing/promptfooconfig.yaml
promptfoo redteam report
```

## Tips

| Mục tiêu | Lệnh |
|---|---|
| Chạy nhanh hơn | `promptfoo eval --max-concurrency 10` |
| Export kết quả | `promptfoo eval --output results.json` |
| CI/CD | `promptfoo eval --pass-rate-threshold 0.8` |
| Xóa cache | `promptfoo cache clear` |

## Tài liệu

- [Configuration Guide](https://promptfoo.dev/docs/configuration/guide)
- [Gemini Provider](https://promptfoo.dev/docs/providers/google)
- [Assertions](https://promptfoo.dev/docs/configuration/expected-outputs)
- [Red-teaming](https://promptfoo.dev/docs/red-team)
- [Examples](https://github.com/promptfoo/promptfoo/tree/main/examples)
