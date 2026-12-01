# Git

ไฟล์นี้ไม่มี `paths:` จึงโหลดทุก session

- agent ใช้ได้เฉพาะ `git status` / `git diff` / `git log` / `git show` ตาม [MainDocs/CORE-RULES.md](../../../MainDocs/CORE-RULES.md) ข้อ 4 (บังคับซ้ำใน `.claude/settings.json`)
- เมื่อแก้ `.gitignore` หรือแนะนำผู้ใช้เรื่อง staging / commit message / branch / ความลับที่อาจหลุด ให้อิง checklist ด้านล่าง
- ถ้าหัวข้อในคู่มือแนะนำให้ commit / push / rebase ให้ **เสนอคำสั่งให้ผู้ใช้รันเอง** ห้ามรันเอง

## Review Checklist (ใช้แนะนำผู้ใช้ — agent ไม่รันคำสั่งที่เปลี่ยนสถานะเอง)

- [ ] **[Status before work](../../../MainDocs/good-code-bad-code-handbook/22-git.md#01-status-before-work)** — A good Git workflow begins by making the current branch and uncommitted changes visible before editing files.
- [ ] **[Interactive staging hunks](../../../MainDocs/good-code-bad-code-handbook/22-git.md#02-interactive-staging-hunks)** — Reviewable commits come from reviewable staging, not from adding every file by habit.
- [ ] **[Atomic commits and messages](../../../MainDocs/good-code-bad-code-handbook/22-git.md#03-atomic-commits-and-messages)** — A commit should describe one coherent change and make the reason visible without reading the whole diff first.
- [ ] **[Branch naming and upstream](../../../MainDocs/good-code-bad-code-handbook/22-git.md#04-branch-naming-and-upstream)** — A branch should tell the team what kind of work it contains and where it syncs by default.
- [ ] **[Fetch, pull, and rebase sync](../../../MainDocs/good-code-bad-code-handbook/22-git.md#05-fetch-pull-and-rebase-sync)** — Sync commands should show what changed upstream before they rewrite or merge local history.
- [ ] **[Reviewing diffs before push](../../../MainDocs/good-code-bad-code-handbook/22-git.md#06-reviewing-diffs-before-push)** — A push should come after a local review pass, not be the first time anyone sees the final diff.
- [ ] **[Conflict resolution without overwriting](../../../MainDocs/good-code-bad-code-handbook/22-git.md#07-conflict-resolution-without-overwriting)** — A conflict is a design review moment; choosing ours or theirs blindly can delete another person's intent.
- [ ] **[Revert vs reset](../../../MainDocs/good-code-bad-code-handbook/22-git.md#08-revert-vs-reset)** — History commands should match whether the commits are already shared with other people.
- [ ] **[.gitignore and secret safety](../../../MainDocs/good-code-bad-code-handbook/22-git.md#09-gitignore-and-secret-safety)** — A repository should make accidental secret and build artifact commits hard to create and easy to catch.
- [ ] **[Tags and release points](../../../MainDocs/good-code-bad-code-handbook/22-git.md#10-tags-and-release-points)** — A release tag should point to a verified commit and carry a clear versioned meaning.
