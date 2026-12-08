# VulDB 填表：照着拷

表单是纯文本，**标记禁用**，所以粘贴内容里不能有表格、星号加粗、井号标题或反引号。下面每个【复制 ↓ … 结束】之间的内容已经是纯文本，原样贴即可。

---

## 供应商

【复制 ↓】
Nextcloud
【结束】

---

## 产品

【复制 ↓】
Nextcloud Server
【结束】

必须写成 `Nextcloud Server`，两个字、首字母大写。VulDB 按产品名关联同产品的多个漏洞，名称写法不一致会被拆成两个产品。

---

## 版本或提交

【复制 ↓】
35.0.3
【结束】

如果要填受影响范围，写 `35.0.3` 即可，这是实测的确切版本。

---

## 漏洞类别

【复制 ↓】
Missing Authorization
【结束】

对应 CWE-862。如果表单是下拉框而不是文本框，找 `CWE-862`；找不到就选 `CWE-639 Authorization Bypass Through User-Controlled Key`。不要选 Information Disclosure，那是后果不是缺陷类型。

---

## 描述

9000 字符上限，下面这段 **5050 字符**，一次能贴完。纯文本，无任何标记。

【复制 ↓】
Nextcloud Server 35.0.3 exposes share metadata across an access control boundary in the files_sharing app, which is shipped and enabled by default.

The endpoint GET /ocs/v2.php/apps/files_sharing/api/v1/shares/inherited accepts a path parameter, resolves the node from the requesting user folder, verifies only that the user holds the reshare permission on that node, then walks up the ancestor chain and formats every share found on each ancestor. The walk is performed as the real owner of the node, obtained at line 1147 of apps/files_sharing/lib/Controller/ShareAPIController.php, and the resulting entries are appended without ever being passed to canAccessShare.

The practical consequence: a user who was given a reshare-capable share on /A/C can read the share records that exist on /A, even though the same user receives HTTP 404 from GET /shares?path=/A. Those records belong to other accounts entirely.

Source location, all line numbers taken from the files shipped inside the official nextcloud:apache image, which are byte identical to the 35.0.3 tag. Controller md5 609d801db45de0e477d4f4c0dc9a0c5a, provider md5 3def5f73c8bd32dfbd5376f4335cf844.

In apps/files_sharing/lib/Controller/ShareAPIController.php the function getInheritedShares is declared at line 1127. The reshare permission guard is at line 1139. The owner switch is at line 1147. The ancestor walk loop is at line 1166. The vulnerable call is at line 1181 and reads getFormattedShares($owner, $node, false, true).

getFormattedShares is declared at line 1041 with the signature (string $viewer, $node = null, bool $sharedWithMe = false, bool $reShares = false, bool $subFiles = false, bool $includeTags = false). The call at line 1181 therefore binds the viewer to the real owner, sets reShares to true and leaves subFiles at false, which reaches ShareManager::getSharesBy with the reshares flag set.

In lib/private/Share20/DefaultShareProvider.php the uid constraint is added under exactly two conditions: when the reshares flag is false, at line 739, or when the reshares flag is true and the node argument is null, at line 742. The vulnerable call satisfies neither. It passes the reshares flag as true and always supplies a node, so control falls through both branches and the query is constrained by file_source alone at line 754. Because the viewer is the real owner, the row set is every share that exists on that ancestor rather than the subset the requesting account is permitted to read.

The formatted rows are then returned to the caller, which is why the response carries share_with, share_with_displayname_unique, note, label, permissions, expiration, file_target, storage_id and the ancestor item_source.

Precondition. Line 1139 requires the reshare permission on the requested node, so the attacker must be a recipient of a share that was granted the reshare bit. That is a normal collaborative setting, not an administrative privilege. A recipient holding only read permissions is rejected at that line: verified with a fourth account holding permissions=1, where the request terminates before the share lookup and returns HTTP 500 with statuscode 996 from an uncaught SharingRightsException rather than a 403. That 500 is mentioned only as proof the guard is enforced and is not part of this report.

Impact boundary, checked and deliberately excluded. File contents are not returned, because the endpoint returns share records rather than file bodies. Link share tokens are not returned: for a public link on the ancestor, the token, url and password fields all come back null, so the recipient learns that a public link exists without being able to use it. There is no write primitive: can_edit and can_delete are false throughout and the endpoint has no mutating variant.

Verification environment. Nextcloud Server 35.0.3 from the official nextcloud:apache image, sqlite backend, fresh instance, four accounts. Against ancestor folder /A the requesting account receives HTTP 404 from GET /shares?path=/A and HTTP 200 carrying carol's share entry from GET /shares/inherited?path=/C. Deleting the target share makes the second call return an empty data array, and recreating it with a different note makes that new note appear immediately, which rules out caching.

Remediation. Option A, scoped to the vulnerable route: in the loop at line 1181, skip any formatted entry for which canAccessShare returns false, matching what the other six share reading paths in the same controller already do. Option B, at the source of the gap: in DefaultShareProvider.php line 741, apply the owner or initiator constraint also when a node is supplied. Option B changes behaviour for every caller that passes the reshares flag with a node and needs the full sharing test suite; Option A is safe for a point release.

A runnable proof of concept that provisions the container, creates the accounts, builds the folder structure and prints every request with its real response is available at the repository listed in the next field. Runtime is about two minutes.
【结束】

---

## 咨询 / 漏洞利用 / 概念验证

这一项贴外部链接。如果表单把它拆成 Advisory、Exploit、Proof of Concept 三格，按下面分配；如果是一格，把三行都贴进去。

Advisory（漏洞公告或相关说明）：

【复制 ↓】
https://github.com/ZSH402/HackerOne-submission-Nextcloud-server
【结束】

Exploit / Proof of Concept（可执行复现）：

【复制 ↓】
https://github.com/ZSH402/HackerOne-submission-Nextcloud-server/blob/main/poc/nextcloud-repro.sh
【结束】

补充证据（四张截图，同一画面内含命令与真实响应）：

【复制 ↓】
https://github.com/ZSH402/HackerOne-submission-Nextcloud-server/tree/main/evidence
【结束】

---

## 评分

VulDB 用 CVSS 3.1 向量字符串，前缀必须是 `CVSS:3.1`，否则校验不过。

【复制 ↓】
CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:N
【结束】

分值 **4.3 Medium**。

八项对照，填完必须算出 4.3：

攻击向量 网络 / 攻击复杂度 低 / 所需权限 低 / 用户交互 没有 / 适用范围 未变 / 保密性 低 / 完整性 没有 / 可用性 没有

---

## 其他

**Want a CVE 必须勾选**，不勾就没有编号。

Credit 填你想署的名字，这个名字会进 CVE 记录。

---

## 提交前自查

- 描述贴进去之后，确认没有变成乱码或被截断（右下标着字符数）
- 描述里一个 Markdown 标记都没有，全是纯文本段落
- 供应商写 Nextcloud，产品写 Nextcloud Server，分开填
- 漏洞类别是 Missing Authorization，不是 Information Disclosure
- 评分是 4.3
- Want a CVE 已勾选
