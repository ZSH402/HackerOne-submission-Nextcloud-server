# Nextcloud Server 35.0.3: missing authorization in the share API

A recipient of a reshare-capable share can read share records that exist on ancestor folders
the recipient cannot access. Metadata only: no file contents, no link tokens, no write
primitive.

The repository name predates the decision to file with VulDB. The package here is built for
VulDB submission; `vuldb-submission.md` is the field-by-field copy source.

| | |
|---|---|
| Vendor | Nextcloud |
| Product | Nextcloud Server |
| Version | 35.0.3 |
| Component | `files_sharing`, shipped and enabled by default |
| Route | `GET /ocs/v2.php/apps/files_sharing/api/v1/shares/inherited?path=<path>` |
| CWE | CWE-862 Missing Authorization |
| CVSS 3.1 | `AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:N` (4.3, Medium) |

## What happens

`ShareAPIController::getInheritedShares()` walks the ancestor chain of the path it is given
and formats every share found on each ancestor, while impersonating the real owner of the
node. It is the only share reading path in that controller which never calls
`canAccessShare()`.

A user who was given a reshare-capable share on `/A/C` can therefore read the share records
that exist on `/A`, even though `GET /shares?path=/A` returns 404 for that same user.

## Repository layout

| Path | Content |
|---|---|
| `vuldb-submission.md` | 填表清单：每个字段中文标注加可直接复制的英文 |
| `cve-summary.txt` | CNA 模板摘要，单行 |
| `technical-details.md` | 根因、代码路径、行号、可达性分析 |
| `remediation.md` | 两种修法的 before/after 代码 |
| `poc/nextcloud-repro.sh` | 一键复现，从起容器到清理约两分钟 |
| `evidence/` | 四张截图，每张同一画面内含命令与实际输出 |
| `DISCLOSURE-TIMELINE.md` | 披露时间线与 vendor 通知状态 |

## Evidence

| File | Shows |
|---|---|
| `evidence/1-bob-cannot-list-A.png` | control: 404 when listing `/A` |
| `evidence/2-bob-reads-carol-share.png` | the leak: 200 returning carol's share |
| `evidence/3-cache-ruled-out.png` | delete then replay returns empty, recreate returns the new note |
| `evidence/4-link-share-token-null.png` | link share visible but `token`/`url`/`password` null |

## Line numbers

Taken from the files shipped inside the official `nextcloud:apache` image, which are identical
to the 35.0.3 tag:

- `ShareAPIController.php` md5 `609d801db45de0e477d4f4c0dc9a0c5a`, function at line 1127
- `DefaultShareProvider.php` md5 `3def5f73c8bd32dfbd5376f4335cf844`, filter at lines 739-755

## Reproduce

```
bash poc/nextcloud-repro.sh
```

Requires Docker. The script starts a throwaway container on port 18099, installs sqlite, and
prints every request with its real response. The container is removed on exit.
