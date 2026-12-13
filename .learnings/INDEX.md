# Learnings Index

本文件由 `update-index.py` 自动生成，汇总 `.learnings/` 目录下的学习记录、错误、功能请求、决策和模式。

## 使用说明

1. 每条记录使用统一格式：`## [ID-YYYYMMDD-XXX] category/title`。
2. 状态包括：`pending`（待处理）、`in_progress`（进行中）、`resolved`（已解决）、`wont_fix`（不修复）、`promoted`（已晋升）。
3. 高价值、复发性的学习应晋升到 `.claude/CLAUDE.md` 或提取为 `.claude/skills/` 下的 Skill。
4. 运行 `python .claude/skills/self-improving-agent/scripts/update-index.py` 可重新生成本文件。

## 统计概览

- **总条目数**: 61
- **按状态**: accepted: 3, active: 10, candidate: 3, open: 17, pending: 10, proposed: 1, resolved: 20, wont_fix: 1

## 各文件汇总

| 文件 | 条目数 | 状态分布 |
|------|--------|----------|
| [LEARNINGS.md](./LEARNINGS.md) | 29 | active: 10, open: 9, pending: 8, resolved: 4 |
| [ERRORS.md](./ERRORS.md) | 26 | open: 8, pending: 2, resolved: 15, wont_fix: 1 |
| [FEATURE_REQUESTS.md](./FEATURE_REQUESTS.md) | 0 | — |
| [DECISIONS.md](./DECISIONS.md) | 3 | accepted: 3, proposed: 1 |
| [PATTERNS.md](./PATTERNS.md) | 3 | candidate: 3, resolved: 1 |

## 按文件索引

### LEARNINGS.md

- [LRN-20261213-001] knowledge_gap
- [LRN-20260717-001] correction
- [LRN-20260711-002] correction
- [LRN-20260711-001] best_practice
- [LRN-20260511-005] best_practice
- [LRN-20260511-002] knowledge_gap
- [LRN-20260511-003] insight
- [LRN-20260719-001] best_practice
- [LRN-20260726-001] correction
- [LRN-20260806-001] knowledge_gap/attachment-move-link-integrity
- [LRN-20260809-001] best_practice/python-reinstall-314
- [LRN-20260815-001] correction/output_format
- [LRN-20260830-001] best_practice/ads_build_settings_materialized_in_debug_dir
- [LRN-20260831-001] correction/stage_lesson_must_persist_immediately
- [LRN-20260911-001] best_practice/big_pdf_split_pipeline_scriptified
- [LRN-20261014-001] best_practice/dual-guide-sync-hook
- [LRN-20261020-001] knowledge_gap/psw_is_bit_position
- [LRN-20261020-002] correction/teach_with_questions_not_commentary
- [LRN-20261020-003] best_practice/proactive_what_why_audit
- [LRN-20261029-001] correction/check-manual-index-before-hunting
- [LRN-20261029-002] best_practice/html-diagram-anti-overlap-and-selfcheck
- [LRN-20261101-001] best_practice/html-tag-balance-after-patch
- [LRN-20261102-001] knowledge_gap/spi-channel-buffers-allowed-semantics
- [LRN-20261108-001] knowledge_gap/dsh-ecosystem-official-vs-community
- [LRN-20261108-002] knowledge_gap/dsh-web-profile-skill-layering
- [LRN-20261112-001] correction/teaching-story-layering
- [LRN-20261112-002] correction/systematic-depth-not-surface
- [LRN-20261112-003] knowledge_gap/freertos-first-task-timer
- [LRN-20261113-001] correction/port-touchpoints-before-boundary

### ERRORS.md

- [ERR-20261213-002] mineru_token_expired_and_flash_size_limit
- [ERR-20261213-001] aurix_headless_build_stale_tree_and_capture
- [ERR-20261126-001] git_fetch_github_flaky_needs_local_proxy
- [ERR-20261126-002] git_bash_cygwin_fork_add_item_error
- [ERR-20260805-001] git_bash_minimal_path_python_grep_missing
- [ERR-20260804-001] git_push_github_connection_timeout
- [ERR-20260804-002] git_upload_push_chinese_commit_message_garbled
- [ERR-20260711-001] git_upload_push_windows_encoding
- [ERR-20260511-001] pip_install_summarize
- [ERR-20260511-003] winget_install_tesseract_poppler
- [ERR-20260630-004] npx_skills_install_github_timeout
- [ERR-20260709-006] missing_pdf_libraries_claude_md_mismatch
- [ERR-20260630-005] npx_skills_skill_name_not_found
- [ERR-20260719-001] bash_heredoc_backtick_substitution
- [ERR-20260726-001] github_push_network_blocked
- [ERR-20260809-001] mineru_api_200_page_limit
- [ERR-20260806-001] environment/gitbash_python_store_stub
- [ERR-20260830-001] integration/wechat_article_fetch_all_channels_blocked
- [ERR-20260911-001] integration/mineru_token_expired_401
- [ERR-20260911-002] tools/bash_exit_code_after_command_substitution
- [ERR-20261102-001] tool/subagent-402-insufficient-balance
- [ERR-20261102-002] tools/ude_workspace_overwritten_by_com
- [ERR-20261108-001] integration/github_raw_and_plugin_index_fetch_flaky
- [ERR-20261108-002] integration/dsh-restart-port-conflict-invisible
- [ERR-20261108-003] tools/ude_messageview_raw_win32_crash
- [ERR-20261201-001] git_fetch_ssh_port22_reset_use_https

### DECISIONS.md

- [ADR-20260511-001] 不安装 WSL2
- [ADR-20260511-002] Kimi-Only 工作流
- [ADR-20260628-001] Claude Code Skills 采用多文件结构

### PATTERNS.md

- [PAT-install-cross-platform] 跨平台安装脚本需要 Windows 适配
- [PAT-workflow-llm-fallback] 无 API Key 时 LLM 工作流降级
- [PAT-skill-folder-structure] Skill 单文件膨胀

---

_Generated at: 2026-12-13T18:56:55.573838+08:00_
