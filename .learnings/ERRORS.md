# Errors

Command failures and integration errors.

> 📑 汇总索引见 [INDEX.md](./INDEX.md)。架构决策见 [DECISIONS.md](./DECISIONS.md)，复发模式见 [PATTERNS.md](./PATTERNS.md)，Skill 注册表见 [SKILL_REGISTRY.md](./SKILL_REGISTRY.md)。

---

## [ERR-20261213-002] mineru_token_expired_and_flash_size_limit

**Logged**: 2026-12-13T19:00:00+08:00
**Priority**: medium
**Status**: resolved
**Area**: docs

### Summary
用 MinerU 解析 495 页 RISC-V 原书：切块成功（195/195/105 页），但精准模式提交返回 401 Unauthorized（环境变量里的 Token 已过期）；改用 flash 免登录模式试第一块，又被 10 MB 单文件限制拒绝。

### Error
```text
错误: 提交被拒（401 Unauthorized）
[错误] 解析失败: file size exceeds lightweight API limit (10MB), please use the standard API or split the file (code: -30001)
```

### Context
- PDF：`计算机组成与设计硬件软件接口risc-v中文.pdf`，216,562,293 B，495 页，扫描版
- 切块目录：`99_Attachments_附件/Computer_Organization_RISCV_原书解析/_parts/`
- 三块大小：83.4 MB / 87.4 MB / 45.7 MB，均远超 flash 10 MB 限制
- `MINERU_API_TOKEN` 环境变量存在，但服务端判定无效/过期

### Suggested Fix
1. 到 https://mineru.net/apiManage/token 生成新 Token
2. `setx MINERU_API_TOKEN "<新token>"`（脚本会读注册表，无需重启终端）
3. 重新运行 `doc_to_md_split.py`，加 `--keep-parts`；切块已存在，可直接续跑/合并
4. 不要把已切块的 `_parts/*.pdf` 提交进 git（大文件、版权材料）

### Resolution
2026-12-13：更新 Token 后，3 块全部解析完成并合并为 `full.md`（14,928 行、412 标题、740 图）；`full.md`/`images` 已入库，索引见 `Computer_Organization_RISCV_08_解析索引.md`。

---

## [ERR-20261213-001] aurix_headless_build_stale_tree_and_capture

**Logged**: 2026-12-13T16:50:00+08:00
**Priority**: high
**Status**: resolved
**Area**: build

### Summary
ADS headless 构建 TC397 FreeRTOS 工程连续失败：`_src_capture/*.src` 快照被当源码参与链接导致 `ltc E108` 重复定义；新增 `TrapSim/` 目录不在 Eclipse workspace 资源树中，makefile 漏编，链接报 `ltc E106 unresolved external: TrapSim_Run`；清空 `.tree` 后 `-import C:/...` 又把 `C:` 当成 URI scheme。最终排除 `_src_capture`、用 `-import file:/C:/...` 重新注册工程后构建通过。

### Error
```text
ltc E108: multiple definitions of symbol "Ifx_Ssw_getCpuWatchdogPassword" in both "Ifx_Ssw_Infra.o" and "Ifx_Ssw_Infra.o"
ltc E106: unresolved external: TrapSim_Run - (Cpu0_Main.o)
org.eclipse.core.runtime.CoreException: No file system is defined for scheme: C
WARNING: No Project matched "FreeRTOS/Debug". Skipping...
```

### Context
- 工程：`C:\Users\11064\Desktop\TC397_Platform_Jason\ADS\FreeRTOS`（TC397 + FreeRTOS + TASKING port）
- 工具链：ADS 1.7.2 捆绑 TASKING v1.1r8；非商业许可禁止命令行独立 `cctc`（`F104`）
- `_src_capture/*.src` 是提交 `097e78e` 保存的启动分析汇编快照；入库后未再构建，问题被隐藏
- headless 只读 Eclipse 资源树快照 `.metadata/.plugins/org.eclipse.core.resources/.root/<n>.tree`，不扫描 IDE 外新建的目录
- `-import` 参数必须是 URI（`file:/C:/...`）

### Suggested Fix
1. `.cproject` 的 `sourceEntries` 首个 `excluding=` 列表加入 `_src_capture`，快照只作资料，不参与编译
2. 新增源目录后：ADS GUI 刷新一次，或删除 `.tree` 后用 `-import file:/C:/...` 重新注册并 `-cleanBuild`
3. 构建失败后检查残留 `AURIX-studioc.exe`，必要时 `taskkill /F /IM AURIX-studioc.exe`
4. 已固化到 `aurix-build-analyze` 技能 `gotchas.md` 第 14–16 条

### Metadata
- Related: `.claude/skills/aurix-build-analyze/gotchas.md`
- Repro: `py -3 .claude/skills/aurix-build-analyze/scripts/build.py --mode headless --analyze`

---

## [ERR-20261126-001] git_fetch_github_flaky_needs_local_proxy

**Logged**: 2026-11-26T00:00:00+08:00
**Priority**: high
**Status**: resolved
**Area**: infra

### Summary
从 GitHub 拉取 Work_Learn（约 1 GB 仓库，落后 29 个提交、需下载约 232 MB）时直连反复失败/挂起；改用本机 Clash 代理（`127.0.0.1:7890`）后一次成功。同时发现：Bash 工具 120 s 超时后残留多个 `git fetch` 进程与 `tmp_pack_*` 残包，会进一步抢带宽、拖慢后续重试。

### Error
```
fatal: unable to access 'https://github.com/zlmjason/Work_Learn.git/':
OpenSSL SSL_read: Connection was reset, errno 10054

error: RPC failed; curl 92 HTTP/2 stream 0 was not closed cleanly: CANCEL (err 8)
error: 15621 bytes of body are still expected
fetch-pack: unexpected disconnect while reading sideband packet
fatal: early EOF
fatal: fetch-pack: invalid index-pack output
```

### Context
- Command: `git pull --ff-only` / `git fetch origin --no-tags`
- Environment: Windows 10 Pro，Git Bash（Git 2.38.1.windows.1），FlClash 未启动时系统无代理（`ProxyEnable=0`，注册表残留 `127.0.0.1:7890`）
- 实测直连速度：raw.githubusercontent.com 约 1.7 KB/s，git 协议约 50 KB/s；需下载 232 MB，git 不支持断点续传，失败即重来
- 多次超时后残留 5+ 个 `git fetch` 进程并行写各自 tmp pack；`.git/objects/pack/` 累积 13 个 `tmp_pack_*` 残包共 244 MB（`git count-objects` 标记为 garbage）
- 下载量估算坑：GitHub compare API 最多返回 300 个文件，会严重低估增量；正确做法是对 `api.github.com/repos/<owner>/<repo>/git/trees/<sha>?recursive=1` 的 blob `size` 求和，与本地 `git ls-tree -r -l -z HEAD` 做差集（不加 `-z` 会被 `core.quotepath` 转义中文路径，导致全部匹配失败）

### Suggested Fix
1. 拉取前确认代理：Clash/FlClash 启动后 mihomo 监听 `127.0.0.1:7890`（另有 7891/7892），执行 `git -c http.proxy=http://127.0.0.1:7890 fetch origin --no-tags`
2. 先用带代理的 `git ls-remote origin HEAD` 秒级验证连通，再 fetch；fetch 成功后用 `git merge --ff-only origin/master` 完成合并（合并本身不联网）
3. 重试前清理残留：`tasklist //FI "IMAGENAME eq git.exe"` 确认无并行 fetch，删除 `.git/objects/pack/tmp_pack_*`（git 标记为 garbage，可安全删除）
4. 大增量（>100 MB）不要依赖直连；失败 2 次即应停下来检查代理，而不是反复重试

### Metadata
- See Also: ERR-20260804-001（push 连接超时，当时无代理可用）
- 关联技能: `git-upload-push`

---

## [ERR-20261126-002] git_bash_cygwin_fork_add_item_error

**Logged**: 2026-11-26T00:00:00+08:00
**Priority**: low
**Status**: resolved
**Area**: infra

### Summary
Git Bash 偶发启动失败：`bash.exe: *** fatal error - add_item ("\??\C:\Program Files\Git", "/", ...) failed, errno 1`（cygwin fork/共享内存问题），同一命令重试仍复现；改用 PowerShell 调用 git 正常。

### Error
```
  0 [main] bash (26372) C:\Program Files\Git\bin\..\usr\bin\bash.exe: *** fatal error - add_item ("\??\C:\Program Files\Git", "/", ...) failed, errno 1
```

### Context
- Command: 任意 Bash 工具调用（如 `git status --short --branch`）
- Environment: Windows 10 Pro 19045，Git Bash；当时 Clash/VSCode/多个 git 进程同时运行
- 现象：连续两次出现；`powershell -NoProfile -Command "Set-Location '<repo>'; git ..."` 可正常执行

### Suggested Fix
1. 遇到该错误改用 PowerShell 调 git：`powershell -NoProfile -Command "Set-Location 'F:\Learn\MarkDown_Learn'; git ..."`
2. 若频繁复发：重启 VSCode、结束残留 bash.exe，或升级 Git for Windows（当前 2.38.1 偏旧）

### Metadata
- 首次触发场景：大仓库 fetch 失败后的连续 git 命令

---

## [ERR-20260805-001] git_bash_minimal_path_python_grep_missing

**Logged**: 2026-08-05T16:00:00+08:00
**Priority**: low
**Status**: resolved
**Area**: infra

### Summary
Claude Code Bash 工具的 Git Bash 环境 PATH 不完整：`python` 及基础 Unix 工具（`grep`、`tail`）均 command not found（exit 127），但脚本内部调用的 `git` 可用。

### Error
```
/usr/bin/bash: line 1: python: command not found
/usr/bin/bash: line 1: grep: command not found
/usr/bin/bash: line 1: tail: command not found
```

### Context
- Command: `python .claude/skills/git-upload-push/scripts/git-upload-push.py status`；`grep -n ... | tail -5`
- Environment: Windows 11, Claude Code VSCode 扩展内嵌 Bash 工具
- Expected: python 在 PATH 中（CLAUDE.md §7 声明 Python 已安装）
- Actual: exit 127。Python 实际位于 `C:\Users\11064\AppData\Local\Programs\Python\Python313\python.exe`，未加入该 shell 的 PATH

### Suggested Fix
1. **Python 调用一律用全路径**：`/c/Users/11064/AppData/Local/Programs/Python/Python313/python <script>`（已验证可用）
2. **文本搜索/读取用 Claude Code 内置工具**（Grep / Read / Glob），不要在 Bash 里调 grep/tail/sed
3. 长期方案：将 Python313 目录加入用户 PATH 环境变量（需重启终端生效）

### Metadata
- 复发关联：与 [ERR-20260709-006]（PDF 库缺失，同一 Python 环境）同源，均为本地 Python 环境未规范化
- 首次触发场景：git-upload-push skill 执行

---

## [ERR-20260804-001] git_push_github_connection_timeout

**Logged**: 2026-08-04T12:00:00+08:00
**Priority**: medium
**Status**: open
**Area**: infra

### Summary
`git push` 到 GitHub 时连接超时/被重置，无法完成远程推送。

### Error
```
fatal: unable to access 'https://github.com/zlmjason/Work_Learn.git/':
Failed to connect to github.com port 443 after 21060 ms: Timed out

fatal: unable to access 'https://github.com/zlmjason/Work_Learn.git/':
OpenSSL SSL_read: Connection was reset, errno 10054

# 另一次重试时 Git Bash 自身崩溃
0 [main] bash (29040) ...: *** fatal error - add_item ("\??\C:\Program Files\Git", "/", ...) failed, errno 1
```

### Context
- Command: `git push`
- Environment: Windows 10 Pro, Git Bash, 无代理
- Expected: 本地 commit 推送到 origin/master
- Actual: 
  - 连接建立失败，21 秒后超时
  - 重试时被服务器重置（errno 10054）
  - 某次重试时 Git Bash 进程自身崩溃，未到达网络层

### Suggested Fix
1. 等待网络恢复后重试 `git push`
2. 检查本地网络或 DNS 是否能解析 github.com
3. 尝试重启 Git Bash / VS Code 窗口，排除 shell 状态异常
4. 如有可用代理，配置 Git 代理：
   ```bash
   git config --global http.proxy http://proxy:port
   git config --global https.proxy http://proxy:port
   ```

### Metadata
- Reproducible: yes (under current network conditions)
- Related Files: `.claude/skills/git-upload-push/scripts/git-upload-push.py`
- See Also: ERR-20260630-004

---

## [ERR-20260804-002] git_upload_push_chinese_commit_message_garbled

**Logged**: 2026-08-04T12:00:00+08:00
**Priority**: medium
**Status**: open
**Area**: tools

### Summary
`git-upload-push` skill 脚本在 Windows 下处理中文 commit message 时仍出现乱码，疑似 ERR-20260711-001 的修复未完全覆盖当前场景。

### Error
```
[master 41733b8] docs: �鵵 Loop Engineering IEEE ����������Ŀ¼
```
commit message 中的中文字符被替换为乱码方块。

### Context
- Command: `python .claude/skills/git-upload-push/scripts/git-upload-push.py push "docs: 归档 Loop Engineering IEEE 论文至附件目录" --yes`
- Environment: Windows 10 Pro, Git Bash, Python 3.13
- Expected: commit message 正确显示中文
- Actual: 中文字符编码损坏，显示为乱码

### Suggested Fix
1. 临时方案：commit message 使用纯 ASCII/英文，避免中文编码问题
2. 修复脚本：检查 `subprocess.run` 的 `encoding` 参数是否同时覆盖 `stdin` 写入路径；必要时对 commit message 先 encode 为 UTF-8 再传入
3. 在 Windows 上设置环境变量 `PYTHONIOENCODING=utf-8` 后再调用脚本
4. 验证：用中文 commit message 重跑脚本，确认 `git log` 输出正确

### Metadata
- Reproducible: yes
- Related Files: `.claude/skills/git-upload-push/scripts/git-upload-push.py`
- See Also: ERR-20260711-001

---

## [ERR-20260711-001] git_upload_push_windows_encoding

**Logged**: 2026-07-11T10:10:00+08:00
**Priority**: medium
**Status**: resolved
**Area**: tools

### Summary
`git-upload-push` skill 脚本在 Windows 中文路径仓库中执行 `git commit` 时因编码问题崩溃，无法完成自动推送。

### Error
```
UnicodeDecodeError: 'gbk' codec can't decode byte 0xac in position 47: illegal multibyte sequence
...
File "...git-upload-push.py", line 33, in run
    return result.stdout.strip()
           ^^^^^^^^^^^^^^^^^^^
AttributeError: 'NoneType' object has no attribute 'strip'
```

### Context
- Command: `python .claude/skills/git-upload-push/scripts/git-upload-push.py push "..." --yes`
- Environment: Windows 11, Git Bash, Python 3.13, 仓库路径含中文目录名
- Expected: 自动完成 `git add -A` → `git commit` → `git push`
- Actual: 脚本在读取 `git commit` 输出时因 GBK 解码失败而崩溃，commit 可能已执行但 push 未完成

### Suggested Fix
1. 临时方案：手动执行 `git add -A && git commit -m "..." && git push origin master`
2. 修复脚本：在 `subprocess.run` 中显式指定 `encoding='utf-8'` 和 `errors='replace'`，避免依赖系统默认编码
3. 同时处理 `master` 默认分支警告：即使 `--yes` 也应允许在默认分支推送，或增加 `--allow-master` 参数

### Metadata
- Reproducible: yes
- Related Files: `.claude/skills/git-upload-push/scripts/git-upload-push.py`
- See Also: LRN-20260711-001

### Resolution
- **Resolved**: 2026-07-19
- **Commit**: fa7fc06
- **Notes**: 按 Suggested Fix 第 2 条修复——`subprocess.run` 显式指定 `encoding="utf-8", errors="replace"`；已用中文 commit message 实测推送成功，GBK 崩溃不再出现。第 3 条（master 警告）确认现有逻辑已满足：`--yes` 时仅警告不阻断，符合用户直推 master 的偏好。

---

## [ERR-20260511-001] pip_install_summarize

**Logged**: 2026-05-11T09:26:17+08:00
**Priority**: medium
**Status**: resolved
**Area**: infra

### Summary
`pip install summarize-cli` failed with "No matching distribution found".

### Error
```
ERROR: Could not find a version that satisfies the requirement summarize-cli
ERROR: No matching distribution found for summarize-cli
```

### Context
- Command: `pip install summarize-cli`
- Environment: Windows PowerShell, Python 3.12.3
- Expected: Install the summarize CLI tool referenced in skills/summarize/SKILL.md
- Actual: PyPI has no package named `summarize-cli`

### Suggested Fix
The correct `summarize` binary is a Go/Rust CLI distributed via Homebrew (`steipete/tap/summarize`), not PyPI. On Windows, either:
1. Install via WSL2 + brew
2. Use direct LLM API calls for URL/file summarization
3. Build from source if repository is available

### Metadata
- Reproducible: yes
- Related Files: skills/summarize/SKILL.md
- See Also: LRN-20260511-002

---

## [ERR-20260511-003] winget_install_tesseract_poppler

**Logged**: 2026-05-11T14:52:00+08:00
**Priority**: medium
**Status**: wont_fix

### Resolution
- **Resolved**: 2026-05-11T14:55:00+08:00
- **Reason**: User decided these features (OCR scanned PDFs, PDF-to-image) are not currently needed. Can be installed manually later if required.
- **Notes**: Basic PDF operations (text/table extraction, merge/split, creation) are fully functional without these dependencies.
**Area**: infra

### Summary
winget installation of Tesseract-OCR and Poppler failed due to network/download issues on Windows.

### Error
```
# Tesseract: timed out after 600s, download stalled at ~7MB / 20.3MB
# Poppler: InternetReadFile() failed. 0x80072ee2 : unknown error
```

### Context
- Commands:
  - `winget install tesseract-ocr.tesseract --silent`
  - `winget install oschwartz10612.Poppler --silent`
- Environment: Windows 11, winget v1.x
- Expected: Install system-level dependencies required by pytesseract and pdf2image Python libraries
- Actual: Downloads failed repeatedly; Tesseract stalled, Poppler returned network error

### Suggested Fix
Install manually when network is stable:
1. **Tesseract-OCR**: Download from https://github.com/tesseract-ocr/tesseract/releases (tesseract-ocr-w64-setup-*.exe)
2. **Poppler**: Download from https://github.com/oschwartz10612/poppler-windows/releases
3. Alternative: Use Scoop or Chocolatey if available (`choco install tesseract poppler`)
4. Note: These are only needed for OCR scanned PDFs and PDF-to-image conversion; basic PDF operations (text/table extraction, merge/split, creation) work without them.

### Metadata
- Reproducible: yes (under current network conditions)
- Related Files: skills/pdf/SKILL.md, AGENTS.md
- See Also: —

---

## [ERR-20260630-004] npx_skills_install_github_timeout

**Logged**: 2026-06-30T00:00:00+08:00
**Priority**: medium
**Status**: resolved
**Area**: infra

### Resolution
- **Resolved**: 2026-06-30T13:08:00+08:00
- **Reason**: GitHub connectivity recovered. Retried installation of the same four skills; three succeeded globally (obsidian-vault, autoresearch, impeccable). One failed due to mismatched skill name in the repository (see ERR-20260630-005).
- **Notes**: The `PromptScript does not support global skill installation` warning appears for PromptScript-based agents but does not prevent Claude Code from loading the skill.

### Summary
`npx skills add <owner/repo@skill>` failed to clone GitHub repositories due to connection timeout on `github.com:443`.

### Error
```
Failed to clone https://github.com/mattpocock/skills.git: ...
fatal: unable to access 'https://github.com/mattpocock/skills.git/':
Failed to connect to github.com port 443 after 21113 ms: Could not connect to server

Failed to clone https://github.com/github/awesome-copilot.git: ...
error: RPC failed; curl 28 Recv failure: Connection was reset

Failed to clone https://github.com/fredrikaverpil/dotfiles.git: ...
fatal: unable to access 'https://github.com/fredrikaverpil/dotfiles.git/':
Failed to connect to github.com port 443 after 21086 ms: Could not connect to server

Failed to clone https://github.com/pbakaus/impeccable.git: ...
fatal: unable to access 'https://github.com/pbakaus/impeccable.git/':
Failed to connect to github.com port 443 after 21089 ms: Could not connect to server
```

### Context
- Commands:
  - `npx skills add mattpocock/skills@obsidian-vault -g -y`
  - `npx skills add github/awesome-copilot@autoresearch -g -y`
  - `npx skills add fredrikaverpil/dotfiles@skill-creator -g -y`
  - `npx skills add pbakaus/impeccable@impeccable -g -y`
- Environment: Windows 11 Home China, Git Bash / MSYS2 shell
- Expected: Install external skills from skills.sh / GitHub
- Actual: All four installations failed at the repository clone step due to GitHub connectivity issues

### Suggested Fix
1. Retry when GitHub connectivity is stable (transient network issue).
2. Configure Git to use an available HTTPS proxy if one is set up in the environment:
   ```bash
   git config --global http.proxy http://proxy:port
   git config --global https.proxy http://proxy:port
   ```
3. Alternatively, clone the skill repositories manually via a working channel and install from local path:
   ```bash
   git clone https://github.com/mattpocock/skills.git
   npx skills add ./skills@obsidian-vault -g -y
   ```
4. For skills.sh packages, check if a mirror or alternate source is available.

### Metadata
- Reproducible: yes (under current network conditions)
- Related Files: .claude/skills/find-skills/SKILL.md
- See Also: ERR-20260511-003

---

## [ERR-20260709-006] missing_pdf_libraries_claude_md_mismatch

**Logged**: 2026-07-09T22:10:00+08:00
**Priority**: medium
**Status**: resolved
**Area**: infra

### Resolution
- **Resolved**: 2026-07-09T22:18:00+08:00
- **Reason**: 通过 `python -m pip install pypdf` 安装 `pypdf` 后，成功提取 `Loop-Engineering-IEEE.pdf` 并完成学习笔记整理。
- **Notes**: 已记录本次依赖缺失；`CLAUDE.md` 环境依赖表仍需同步更新，避免后续会话再次假设 PDF 库已预装。

### Summary
`CLAUDE.md` 声称已安装 `pypdf`、`pdfplumber`、`PyPDF2`，但当前 Python 环境中全部缺失，导致无法本地提取 PDF 文本。

### Error
```
ModuleNotFoundError: No module named 'pdfplumber'
ModuleNotFoundError: No module named 'pypdf'
ModuleNotFoundError: No module named 'PyPDF2'
```

### Context
- 命令：尝试用 `pdfplumber`、`pypdf`、`PyPDF2` 读取 `Loop-Engineering-IEEE.pdf`
- 环境：Windows 11, Python 3.13.3 (`/c/Users/11064/AppData/Local/Programs/Python/Python313/python`)
- 预期：按 `CLAUDE.md` 第 6 节环境依赖，PDF 库应已安装
- 实际：`pip list | grep -i pdf` 无输出

### Suggested Fix
1. 安装 `pypdf`（现代 PyPDF2 继任者，推荐）或 `PyPDF2` 以兼容现有 `summarize.py`
2. 同步更新 `CLAUDE.md` 环境依赖表，移除过时声明或添加安装命令
3. 对于本项目（文档知识库），基本 PDF 文本提取能力即可满足需求

### Metadata
- Reproducible: yes
- Related Files: `CLAUDE.md`, `.claude/skills/summarize/summarize.py`, `.claude/skills/pdf/SKILL.md`
- See Also: LRN-20260511-005 (summarize.py Windows 替代实现)

---

## [ERR-20260630-005] npx_skills_skill_name_not_found

**Logged**: 2026-06-30T13:08:00+08:00
**Priority**: low
**Status**: resolved
**Area**: skills

### Resolution
- **Resolved**: 2026-06-30T21:16:00+08:00
- **Reason**: The intended skill was actually named `skillify` in the same repository. Installed successfully with `npx skills add fredrikaverpil/dotfiles@skillify -g -y` and copied to the project local `.claude/skills/` directory.
- **Notes**: The search result for `skill-creator` matched the repository but not the exact skill name inside it.

### Summary
`npx skills add fredrikaverpil/dotfiles@skill-creator` failed because the repository does not contain a skill named `skill-creator`.

### Error
```
No matching skills found for: skill-creator

Available skills:
  - aip
  - codebase-audit
  - gh-cli
  - gh-pr
  - git-commit
  - golang-style
  - neovim
  - nvim-config
  - nvim-plugin
  - obsidian
  - plan-interview
  - proof
  - self-review
  - skillify
```

### Context
- Command: `npx skills add fredrikaverpil/dotfiles@skill-creator -g -y`
- Environment: Windows 11 Home China, Git Bash / MSYS2 shell
- Expected: Install a skill named `skill-creator`
- Actual: The repository `fredrikaverpil/dotfiles` only exposes a skill named `skillify`

### Suggested Fix
Install the correct skill name from the same repository:

```bash
npx skills add fredrikaverpil/dotfiles@skillify -g -y
```

Or search for another skill creator helper if `skillify` is not the intended one.

### Metadata
- Reproducible: yes
- Related Files: .claude/skills/find-skills/SKILL.md
- See Also: ERR-20260630-004

---


---

## [ERR-20260719-001] bash_heredoc_backtick_substitution

**Logged**: 2026-07-19
**Priority**: medium
**Status**: resolved
**Area**: tools

### Summary
向 Markdown 文件追加内容时，未加引号的 heredoc（`<< EOF`）导致文中反引号路径被 bash 当作命令替换执行，内容被吞并产生大量 "command not found" 噪音。

### Error
```
.claude/CLAUDE.md: line 5: ---: command not found
.claude/skills/autoresearch/SKILL.md: line 2: name:: command not found
...
```
写入结果的 `**文件**: ` 一行中 4 个反引号路径全部消失，变成空逗号列表。

### Context
- Command: `cat >> file << EOF`（heredoc 含 `$TS` 变量与多个反引号包裹的路径）
- Environment: Windows 11 Git Bash
- 原因：未加引号的 heredoc 会同时展开 `$变量` **和**反引号命令替换；被"执行"的是 Markdown 文档，逐行报错但无副作用

### Suggested Fix
含 Markdown 反引号的内容一律用带引号的定界符 `<< 'EOF'`（全不展开）；如确需变量展开，先对反引号转义 `\``，或改用 Write/Edit 工具写文件。

### Metadata
- Reproducible: yes
- Related Files: 本次追加操作（Work 仓库 `.learnings/LEARNINGS.md` 已手动修复）

### Resolution
- **Resolved**: 2026-07-19
- **Notes**: 当场发现并用 Edit 修复被吞行；本条用 `<< 'EOF'` 写入验证通过。

---

## [ERR-20260726-001] github_push_network_blocked

**Logged**: 2026-07-26T23:35:00+08:00
**Priority**: medium
**Status**: resolved
**Area**: infra

### Resolution
- **Resolved**: 2026-07-31
- **Notes**: 网络自行恢复后 SSH 推送一次成功（`989f514..d996bc9 master -> master`），与 ERR-20260630-004 同模式：GFW 干扰为间歇性，无需改配置，等待恢复后重试即可。

### Summary
git push 到 GitHub 全面失败：SSH 22 端口超时、SSH 443 端口连接重置、HTTPS 推送反复被重置（TLS EOF / HTTP2 framing / connect timeout），本机无代理可用。提交已安全保存在本地 master，待网络恢复后补推。

### Error
```
ssh: connect to host github.com port 22: Connection timed out
ssh -p 443 git@ssh.github.com → Connection reset by 20.205.243.160 port 443
git push https://... → Recv failure: Connection was reset
                     → TLS connect error: unexpected eof while reading
                     → Failed to connect to github.com port 443 after 21078 ms
                     → Error in the HTTP2 framing layer
git -c http.version=HTTP/1.1 push → SSL_read: unexpected eof while reading
```

### Context
- Command: `git push`（SSH 远程与一次性 HTTPS URL 均试过，共 6 次尝试，含强制 HTTP/1.1）
- Environment: Windows 11, Git Bash, 国内网络；本机 7890/7897/10809/1080/10808/8889 端口均无代理监听
- 对比现象：`curl -sI https://github.com` 曾返回 200——主页可达但 git 推送（POST 大数据）被针对性重置，符合 GFW 间歇性/按流量特征干扰
- 本地提交 `f67ce4c` 已在 master，内容未丢失

### Suggested Fix
1. 网络恢复后直接 `git push origin master`（参照 ERR-20260630-004，同类问题曾自行恢复）
2. 若用户有可用的系统代理/VPN，启动后用 `git -c http.proxy=http://127.0.0.1:<port> push origin master` 推送
3. 不建议通过第三方 GitHub 镜像站推送（凭据需经镜像中转，有泄露风险）

### Metadata
- Reproducible: yes (under current network conditions)
- Related Files: 无（网络层问题）
- See Also: ERR-20260630-004
- Pattern-Key: network.github_unreachable
- Recurrence-Count: 2

## [ERR-20260809-001] mineru_api_200_page_limit

**Logged**: 2026-08-09
**Priority**: medium
**Status**: resolved
**Area**: tools

### Summary

MinerU 云端 API 单文件上限 200 页，252 页的扫描书直接提交报错 `number of pages exceeds limit (200 pages), please split the file and try again`。

### Suggested Fix

1. 大 PDF 先用 pypdf 按 ≤200 页切块（PdfWriter 逐块写出）
2. 逐块调 `doc_to_md.py`，输出 `full_partN.md`
3. `cat` 按序合并为 `full.md`；图片目录为哈希命名，多块共用 `images/` 无冲突
4. 合并验证后删除中间 part 文件

### Metadata

- Reproducible: yes
- Related Files: `.claude/skills/mineru-pdf-parser/scripts/doc_to_md.py`
- Pattern-Key: mineru.page_limit_split
- Recurrence-Count: 1
- First-Seen: 2026-08-09

## [ERR-20260806-001] environment/gitbash_python_store_stub

**Logged**: 2026-08-06
**Priority**: high
**Status**: resolved
**Area**: tools

### Summary

Git Bash (MSYS2) 中 `python` / `python3` 解析到 WindowsApps 的 App Execution Alias 占位 stub，执行报 `cannot execute: required file not found`。所有依赖裸 `python` 的 hook 命令与脚本调用在 Git Bash 下直接失败，须用 `py -3`。

### Details

- `which python` → `/c/Users/11064/AppData/Local/Microsoft/WindowsApps/python`（PATH 排位最前，为 Store 别名 stub）
- MSYS2 无法执行 App Execution Alias reparse point（已知限制）；cmd 下 `where python` 同样只有该 stub
- 实际解释器：`C:\Users\11064\AppData\Local\Programs\Python\Python314\python.exe`（3.14.7），由 `py -3` 启动器正确解析
- 影响面：`.claude/settings.json` 的 hook 命令、所有以 `python xxx.py` 形式写的用法（若经 Git Bash 执行）
- 暴露场景：配置 PostToolUse hook 时裸 `python` 完全无法运行脚本

### Suggested Fix

1. Git Bash / hook 场景一律 `py -3 script.py`
2. hook 命令实例：`py -3 "${CLAUDE_PROJECT_DIR:-.}/.claude/hooks/doc_review_on_md_edit.py"`
3. 文档中 `python` 示例若在 Git Bash 执行失败，替换为 `py -3`

### Metadata

- Reproducible: yes
- Related Files: `.claude/settings.json`, `.claude/hooks/doc_review_on_md_edit.py`
- See Also: ERR-20260805-001（同为 Git Bash 环境 PATH/工具可见性问题）
- Pattern-Key: env.gitbash_python_stub
- Recurrence-Count: 1
- First-Seen: 2026-08-06

## [ERR-20260830-001] integration/wechat_article_fetch_all_channels_blocked

**Logged**: 2026-08-30
**Priority**: medium
**Status**: open
**Area**: tools

### Summary

抓取微信公众号文章（mp.weixin.qq.com）全部渠道失败：Exa MCP 未配置、Jina Reader 被 CAPTCHA 拦截（空响应）、summarize 脚本仅获取到验证页、Camoufox 工具未安装、WebFetch 域名安全校验失败。agent-reach 的 web 类推荐链路在本机全部不可用。

### Details

- `mcporter list`：仅配置 douyin、MiniMax 两个 MCP server，且均 offline；无 exa
- `curl r.jina.ai/<微信URL>`：空输出（与 web.md 文档所述 CAPTCHA 拦截一致）
- `summarize.py --print-content`：requests+bs4 拿到的是微信反爬验证/引导页碎片，无正文
- `~/.agent-reach/tools/wechat-article-for-ai/`：不存在（Camoufox 方案需额外安装浏览器）
- WebFetch：`Unable to verify if domain mp.weixin.qq.com is safe to fetch`
- 2026-11-08：DSH `web_fetch` 访问 mp.weixin.qq.com 文章被重定向到 `wappoc_appmsgcaptcha` 验证页（「环境异常，完成验证后即可继续访问」），同样拿不到正文

### Suggested Fix

1. 短期：请用户复制正文 / 存为 PDF 后走 mineru-pdf-parser 或 summarize 本地文件路径
2. 中期（需用户决策）：配置 Exa MCP（需 API key）或安装 agent-reach 的 wechat-article-for-ai（Camoufox 浏览器，较重）
3. 配置完成后在 agent-reach web.md 或本文件补充可用链路验证结果

### Metadata

- Reproducible: yes
- Related Files: `.claude/skills/agent-reach/references/web.md`, `.claude/skills/summarize/summarize.py`
- Pattern-Key: integration.wechat_antibot
- Recurrence-Count: 2
- First-Seen: 2026-08-30
- Last-Seen: 2026-11-08

---

## [ERR-20260911-001] integration/mineru_token_expired_401

**Logged**: 2026-09-11T23:32:00+08:00
**Priority**: high
**Status**: resolved
**Area**: tools

### Resolution

- **Resolved**: 2026-09-11T23:35:00+08:00
- **Notes**: 用户在 mineru.net 后台生成新 token（新格式为 `sk-` 前缀 51 字符，旧格式为 402 字符 JWT），`setx` 后脚本从注册表回退读取、认证通过，批量转换正常运行。经验证：新 token 提交/查询均正常，200 页块约 2 分钟完成。

### Summary

MinerU API Token（JWT）已过期，全量转换批次首个文件提交即被拒：`401 Unauthorized`。Token 本身配置正确（402 字符 JWT），仅需更换新 token，无需改脚本或配置。

### Error

```
httpx.HTTPStatusError: Client error '401 Unauthorized' for url 'https://mineru.net/api/v4/file-urls/batch'
```

### Details

- JWT payload 解码：签发 2026-05-16 10:33，exp = 2026-08-14 10:33（有效期约 90 天）
- 2026-08-09 转换 SoC 书时仍在有效期内，之后失效
- 诊断方法：base64url 解码 JWT 第二段读 `exp` 字段（`datetime.fromtimestamp(exp)`），不打印 token 内容
- 本机无其他 token 来源（`.mineru`、`settings.json` env 均无）

### Suggested Action

1. 登录 <https://mineru.net/apiManage/token> 生成新 token
2. `setx MINERU_API_TOKEN "<新token>"`；注意当前 VSCode/终端会话不继承新环境变量——`doc_to_md_split.py` 已加 Windows 注册表回退读取（`HKCU\Environment\MINERU_API_TOKEN`），无需重启
3. 重跑 `doc_to_md_split.py`（断点续跑：已完成的块自动跳过）
4. 长期：MinerU token 有效期约 90 天，过期前主动更换

### Metadata

- Reproducible: yes
- Related Files: `.claude/skills/mineru-pdf-parser/scripts/doc_to_md_split.py`
- Pattern-Key: integration.mineru_token_expiry
- Recurrence-Count: 1
- First-Seen: 2026-09-11

---

## [ERR-20260911-002] tools/bash_exit_code_after_command_substitution

**Logged**: 2026-09-11T23:32:00+08:00
**Priority**: medium
**Status**: open
**Area**: tools

### Summary

批量运行日志中 `echo "... $(date '+%F %T') EXIT=$? ..."` 恒显示 `EXIT=0`，掩盖了脚本真实失败。同一词内 bash 按**从左到右**执行展开：`$(date)` 命令行替换先执行并把 `$?` 置为 date 的退出码（0），其后的 `$?` 拿到的已不是上一条命令的退出码。

### Error

```
[已崩溃的 Python 脚本]  ... traceback ...
===== 2026-09-11 23:27:29 EXIT=0 : ...   ← 实际应为 EXIT=1
```

### Details

- 场景：后台批处理日志用一行 echo 同时打时间戳与退出码
- bash 展开展开顺序中，命令替换与参数展开按词内从左到右进行，命令替换会改写 `$?`
- 后果：失败被记录为成功，排障时误判

### Suggested Action

- 紧跟上一条命令立刻存码：`cmd; rc=$?; echo "... EXIT=$rc ..."`
- 或使用 `set -e` / `||` 显式处理失败

### Metadata

- Reproducible: yes
- Related Files: 本次 MinerU 批处理 runner（一次性命令）
- Pattern-Key: tools.bash_exit_code_clobber
- Recurrence-Count: 1
- First-Seen: 2026-09-11

## [ERR-20261102-001] tool/subagent-402-insufficient-balance

**Logged**: 2026-11-02
**Priority**: high
**Status**: pending
**Area**: 子代理编排（Agent 工具）

### Summary

并行启动 3 个 general-purpose 子代理做对抗性评审，全部在运行中途以 `API Error: 402 Insufficient Balance`（model: deepseek-flash）终止，均未产出报告。

### Details

- 3 个代理分别在"即将开始核对源码 / 已通读待核对 / 已定位窄屏溢出"阶段中断，说明失败与任务内容无关，是账户额度问题
- 任务状态为 `failed`，结果字段只留下中断前的一句话进度，不能当作评审结论使用
- 影响：用户要求的"另外 agent 做对抗性评审"未能完成，改由主会话自查
- **2026-12-02 复现**：验证体系文档（VF_00–VF_07 + SPI 分解）的对抗性评审 agent 同样在运行中 402 终止，未产出任何缺陷清单；本轮按"未做独立校验"记录，待额度恢复后重跑

### Suggested Action

- 启动多代理评审前，先用一次极小的 Agent 调用探活；失败则直接改主会话自查
- 子代理失败时不要假设其"部分完成了"，只能按零产出处理
- 额度恢复后可重跑同一批评审任务

### Metadata

- Related Files: 6 篇 SPI MCAL 笔记 + Config_Explorer.html
- Pattern-Key: agent.api.balance_exhausted
- Recurrence-Count: 2
- Last-Seen: 2026-12-02

---

## [ERR-20261102-002] tools/ude_workspace_overwritten_by_com

**Logged**: 2026-11-02T23:20:00+08:00
**Priority**: high
**Status**: open
**Area**: tools / UDE COM 自动化

### Summary

用 UDE COM 做自动化探测时，调用 `StartAndCreateWorkspace("UDEVisualPlatform.exe", <已存在的 TC397 workspace>, <cfg>, 1)`，把用户已有的 `TC397_PlatForm_Debug.wsx`（2021 格式，最后修改 2026-10-20）覆盖成了一个新的 UDE 4.8 空工作区（104,808 字节，创建时间 2026-11-02 23:13）。

### Error

- 覆盖前：`ProdInfoString=2021`，`CreationDate=21.12.2025 12:39:07`，`LastWriteDate=20.10.2026 21:29:58`
- 覆盖后：`ProdInfoString=4.8`，`CreationDate=02.11.2026 23:13:02`
- COM 实际启动的是 `F:\UDE4.8\UDEVisualPlatform.exe`，不是 `C:\Program Files\pls\UDE Starterkit 2021`；`UDELauncher` 的 COM 注册指向 UDE 4.8

### Details

- `StartAndOpenWorkspace("UDEVisualPlatform.exe", wsp, $null)` 可以正常打开已有 workspace（3 参数）
- `StartAndCreateWorkspace(..., wsp, cfg, 1)` 的语义是“创建新 workspace 到该路径”，路径已存在时会直接覆盖，不是“打开或创建”
- 发现后已保留覆盖后的文件为 `TC397_PlatForm_Debug.wsx.ude48_20261102`
- 已把同目录的 `TC397_PlatForm_Debug_122125123907.wsx`（2021 格式，最后修改 2026-08-30）复制回 `TC397_PlatForm_Debug.wsx`，恢复到最后可用备份；2026-08-30 至 2026-10-20 之间的窗口布局/断点等改动可能丢失
- 连接失败报告 `__connection_failed_report__Controller0_Core0_2026_11_02.txt` 为本次无板连接测试产生

### Suggested Action

- 打开已有 workspace 一律用 `StartAndOpenWorkspace(exe, wsp, None)`；只有目标路径不存在时才用 `StartAndCreateWorkspace`
- 做任何 UDE COM 写操作前，先 `Copy-Item` 备份 `.wsx`
- 明确 COM 解析到的 exe（`Get-CimInstance Win32_Process` 看 CommandLine），不要假设是 Starterkit 2021
- 无头自动化先设 `UDEApplication.EnableUserInterface = False` / 合适的 `GUIMode`，并先做只读 `Connected` / `State` 探测

### Metadata

- Reproducible: yes
- Related Files: `C:\Users\Public\Documents\pls\UDESTK 2021\Workspaces\TC397_PlatForm_Debug.wsx`, `F:\UDE4.8\UDEVisualPlatform.exe`
- Pattern-Key: tools.ude.com_create_overwrites_workspace
- Recurrence-Count: 1
- First-Seen: 2026-11-02

## [ERR-20261108-001] integration/github_raw_and_plugin_index_fetch_flaky

**Logged**: 2026-11-08T16:45:00+08:00
**Priority**: low
**Status**: open
**Area**: 网络抓取（调研任务）

### Summary

调研 DSH 插件生态时，`raw.githubusercontent.com` 等静态内容源偶发 30s 超时 / `fetch failed`；GitHub 仓库 HTML 页、npmjs.com、dshbase.com、dshplugin.online 也各出现一次不可达。同一 URL 稍后重试可成功，判断为网络抖动而非域名级封锁。

### Details

- `raw.githubusercontent.com` 读取 dshfind、dsh-superagent-prototype 的 README 成功，随后对 `omdsh-dev/dsh-mnemon`、`bowenliang123/dsh-context`、`shanliuling/dsh-image-gen` 连续超时
- `cdn.jsdelivr.net` 对 GitHub 文件返回 302 到 raw.githubusercontent.com，`web_fetch` 不跟随跨域重定向 → 该 CDN 通道不可用
- GitHub HTML 页、npmjs.com、dshbase.com、dshplugin.online 均有失败记录；无固定域名规律
- 微信文章属已知硬阻塞（见 ERR-20260830-001），本次同样被 CAPTCHA 拦截

### Suggested Action

- GitHub 内容优先用 `raw.githubusercontent.com`，失败后间隔重试；不要用 jsDelivr 作为替代（会被 302 挡住）
- 拿不到原文时用搜索结果摘要交叉验证，并在结论中明确标注"未读原文/待验证"
- 需要稳定的第三方检索能力时，再评估配置 Exa 等检索 MCP（需用户决策）

### Metadata

- Reproducible: no（网络抖动，非稳定复现）
- Pattern-Key: tools.web.fetch_flaky
- Recurrence-Count: 1
- First-Seen: 2026-11-08

## [ERR-20261108-002] integration/dsh-restart-port-conflict-invisible

**Logged**: 2026-11-08T17:45:00+08:00
**Priority**: medium
**Status**: open
**Area**: DSH Web 服务运维

### Summary

用户"重启 DSH"后技能配置未生效：旧的 `dsh web` 进程（PID 151188，14:17 启动）仍占用 `127.0.0.1:3080`，新启动的实例因 `EADDRINUSE` 失败退出，但留下了新的 startup 日志，容易误判为"已重启"。

### Error

```
error: Error: listen EADDRINUSE: address already in use 127.0.0.1:3080
```

### Details

- 端口占用核实：`Get-NetTCPConnection -LocalPort 3080 -State Listen` 返回 OwningProcess=151188，且该进程 CreationDate=14:17:18（未变化）
- 新 startup 日志 `startup-2026-11-08T09-39-51.921Z-*.log` 存在 ≠ 重启成功；该日志尾部即 EADDRINUSE 错误
- 父进程 cmd.exe 114064 同样存活（`/d /s /c "dsh web ..."`），新旧实例共用同一命令行
- 判据缺失导致"用户说重启了/日志有新文件"被当成生效，实际配置（cordis.patch.yml 的 customSkillDirs）未加载，`skill` 工具仍报 unknown

### Suggested Action

- 重启 DSH 前必须先终止旧进程树：`taskkill /PID <dsh web node PID> /T /F`（或关闭启动它的终端/快捷方式），确认 `Get-NetTCPConnection -LocalPort 3080` 无监听后再启动
- 重启是否生效的硬判据：进程 CreationDate 变新 + 端口 OwningProcess 换成新 PID + `skill` 能加载项目技能；不要只看日志文件有无新增
- 重启会中断当前会话，但会话已持久化，重开后可从历史继续

### Metadata

- Reproducible: yes
- Related Files: `C:\Users\11064\.dsh\profiles\web\cordis.patch.yml`
- Pattern-Key: tools.dsh.restart_port_conflict
- Recurrence-Count: 1
- First-Seen: 2026-11-08

---

## [ERR-20261108-003] tools/ude_messageview_raw_win32_crash

**Logged**: 2026-11-08T18:15:00+08:00
**Priority**: high
**Status**: open
**Area**: UDE 自动化 / Win32 消息读取

### Summary

为读取 UDE Starterkit 2021 的 Message View，向内部 `SysListView32` 发送手工构造的 `LVM_GETITEMTEXTW`（`LVITEM` 结构用 C# 自定义布局），触发 UDE 内部错误/访问违例，UDE 弹出 “UDEVisualPlatform is closed due to an internal error !” 并退出。

### Details

- Message View 的内部结构：`UDE:Messages` 自定义 Pane → `SysListView32`（HWND 986008，ID 59648）
- 直接用 `SendMessage(LVM_GETITEMTEXTW)` + 手工 `LVITEM` 可能因 64 位结构布局/跨进程指针不匹配导致崩溃
- UDE 工作区文件未被修改（`TC397_PlatForm_Debug.wsx` mtime 仍为 2026-11-02 23:38）
- UDE 日志目录生成/已有 `__UDENETPlatform_problem_report__.txt`
- 崩溃前 “Multicore / multi program loader” 对话框仍在：`OK` / `Cancel` / `Help`，`= Binary`、`= Symbols`、`Additional download`

### Suggested Action

- 不要对 UDE 的 Message View 使用原始 Win32 `LVM_GETITEMTEXT`/跨进程指针
- 优先使用 UDE 自带 `MessageLog.SaveToFile(path, append)`，或界面右键 Save to file / 复制到剪贴板
- 只读监控用 UI Automation 的 `TextPattern`/`ValuePattern`，不要 SendMessage 写指针
- 自动化下载时优先走 UDE 宏脚本（`-s` + `CreateObject("UDESTK.ApplicationRoot.2021")`），并用 UIA 安全点击 “Multicore / multi program loader” 的 OK

### Metadata

- Reproducible: yes（勿重复）
- Related Files: `C:\Program Files\pls\UDE Starterkit 2021\UDEVisualPlatform.exe`, `C:\Users\Public\Documents\pls\UDESTK 2021\Log\__UDENETPlatform_problem_report__.txt`
- Pattern-Key: tools.ude.messageview_raw_win32_crash
- Recurrence-Count: 1
- First-Seen: 2026-11-08

---

## [ERR-20261201-001] git_fetch_ssh_port22_reset_use_https

**Logged**: 2026-12-01T00:40:00+08:00
**Priority**: medium
**Status**: resolved
**Area**: infra

### Summary
`git fetch origin` 走 SSH（`git@github.com:22`）连续两次被对端重置，拉取失败；同一时刻 HTTPS 直连一次成功。改用 HTTPS 作为 fetch 传输后正常。

### Error
```
Connection reset by 20.205.243.166 port 22
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```

### Context
- Command: `git fetch --all --prune`、`git fetch origin`（重试 2 次，间隔 2 s）
- Remote：`origin git@github.com:zlmjason/Work_Learn.git`
- 环境：Windows + Git Bash；同日 HTTPS 到 github.com 可用（未启用代理）
- 成功路径：`git fetch https://github.com/zlmjason/Work_Learn.git master:refs/remotes/origin-https/master`

### Suggested Fix
1. 本机 fetch 优先 HTTPS：`git fetch https://github.com/<owner>/<repo>.git master:refs/remotes/origin/master`
2. 仍要用 SSH 时，先 `git ls-remote origin HEAD` 秒级验证连通；失败再切 HTTPS 或代理（见 ERR-20261126-001）
3. 拉取后先看分歧再合并：`git log --oneline HEAD..origin/master`、`git merge-base --is-ancestor`

### Metadata
- Reproducible: yes
- Related Files: `.git/config`（`remote.origin.url`）
- Pattern-Key: infra.git.ssh_port22_blocked
- Recurrence-Count: 1
- First-Seen: 2026-12-01
