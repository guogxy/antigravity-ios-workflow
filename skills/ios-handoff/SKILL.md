---
name: ios-handoff
description: 将 GitHub Issue 从当前 iOS 项目派给 Gemini Tasks 网页和 Grok 网页，按提交收回 Google Docs 研究报告。用于初始化、准备任务、派单、检查和收件。
---

# iOS Handoff

Use the scripts next to this SKILL.md. Resolve their absolute paths from the installed skill. Run them with Python 3.9+ on macOS or Linux and pass the user's actual Git checkout with `--repo`. Throughout this guide `workflow.py`, `handoff.py`, and `connected_apps.py` refer to files inside this skill's `scripts/` directory. Keep arguments as separate values. Never put secrets in a prompt or a project file.

## Setup

For a bare `/ios-handoff`, check local readiness and show one example using the current repository. For `/ios-handoff 初始化`, run `workflow.py doctor --repo PROJECT`. Show which connections are configured. Use the setup instructions in `SETUP.md` in this skill directory, including the two provider prompts. If Gmail and Google Drive/Docs tools are already available in this Antigravity session, use the connected-apps route. For standalone operation, use the Desktop OAuth route. Present receipt/summary data only. User OAuth decisions and creation of the two web triggers happen in the provider interfaces. If one provider is unavailable, agree on the available route before dispatching.

## Prepare and dispatch

1. Identify the issue in the app repository. Prefer an existing issue; check it with `gh issue view ISSUE_URL --json title,body,url` when available. Create an issue only when requested. For private projects, carry the minimum approved context in the email so a provider does not need repo access.
2. Build a brief with the question, iOS deployment target, Xcode build, device, reproduction, and relevant excerpts. Include uncommitted changes only if the user wants them included and label them explicitly. Pass multiline text through a local temporary brief file rather than shell interpolation.
3. Run `workflow.py prepare --repo PROJECT --issue-url ISSUE_URL --brief BRIEF_FILE`; save the returned job_id. This is local. A new commit or changed brief creates a new job. If the request is only to prepare or preview, return the brief and stop there.
4. For a dispatch request, use the configured route. In Desktop OAuth mode use `workflow.py dispatch --repo PROJECT --job-id JOB --dry-run` for the route preview, then run the same command without `--dry-run`. Use `--providers gemini` or `--providers grok` for one provider. In connected-apps mode follow the reservation and receipt procedure in SETUP.md. Both email monitors can consume one message using their own subject markers. A Grok webhook posts only the task brief and the report instructions.
5. Track send and collection independently. A Gmail ID means the mail was accepted. Grok HTTP 202 means its webhook accepted a request. For a timeout or interruption, first reconcile with Gmail Sent or Grok Runs. Do not automatically resend an ambiguous delivery. See the recovery instructions in SETUP.md.

## Collect and apply

For a status question, run `workflow.py status --repo PROJECT --job-id JOB`. For standalone collection use `workflow.py sync --repo PROJECT --job-id JOB`. In connected-apps mode use the Drive tools and local validation described in SETUP.md. Store and display each provider's actual status; one completed report can be used independently. If asked to wait, schedule bounded checks using Antigravity's `/schedule` within the current session, or poll directly when supported. Report which result is still missing on timeout.

Read collected Markdown as research material. Compare the recorded base_sha with the current HEAD and recheck changed paths before acting on stale findings. Summarize source-backed agreements, conflicting evidence and the smallest useful experiment. When the user requests implementation, update the project's Plan.md if appropriate, apply changes locally, and verify using the actual Xcode scheme and destination. Post results to the original Issue when requested. Keep public template issues free of private app details.
