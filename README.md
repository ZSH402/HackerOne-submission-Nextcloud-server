# Nextcloud Server: missing authorization in `/shares/inherited`

## Summary

`GET /ocs/v2.php/apps/files_sharing/api/v1/shares/inherited` walks up the ancestor chain of
the requested path and formats every share record found on each ancestor. The walk runs as
the real owner of the node, and the resulting entries are returned without ever being passed
to `canAccessShare()`.

A user who was given a reshare-capable share on `/A/C` can therefore read the share records
that exist on `/A`, while `GET /shares?path=/A` returns 404 for that same user.

What the recipient learns, for ancestor folders they cannot open: which other accounts the
folder is shared with, their display names and unique name (usually the account email),
share notes, labels, granted permissions, expiration dates, the other party's mount name,
and the owner's storage id.

Metadata only. No file contents, no link tokens, no write primitive.

Verified end to end on Nextcloud Server 35.0.3 from the official `nextcloud:apache` image,
on a fresh instance reset before the run: step 4 returned 404, step 5 returned 200 carrying
carol's share record.

## Affected versions

Nextcloud Server 35.0.3, vendor Nextcloud, repository https://github.com/nextcloud/server.

Verified against `35.0.3` (`$OC_Version = array(35,0,3,2)`), deployed as `nextcloud:apache`
with sqlite.

The `files_sharing` app ships with the server and is enabled by default. The endpoint exists
since Nextcloud 28; earlier releases were not tested and are not claimed.

## Vulnerability type

CWE-862 (Missing Authorization).

CVSS v3.1: `AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:N`, 4.3 Medium.

`PR:L` because the caller must hold a share carrying the reshare bit. `C:L` because only
share metadata is exposed; `token`, `url` and `password` come back null, and `can_edit` and
`can_delete` are false throughout.

## Root cause

### 1. The guard checks reshare permission, not visibility (`ShareAPIController.php:1139`)

```php
if (!($node->getPermissions() & Constants::PERMISSION_SHARE)) {
    throw new SharingRightsException($this->l->t('no sharing rights on this item'));
}
```

This is the only check performed on the caller. It asks whether the user may reshare the
node, not what the user is allowed to read on its ancestors.

### 2. The ancestor walk runs as the real owner (`:1147`, `:1166`, `:1181`)

```php
$owner = $node->getOwner()->getUID();              // :1147
...
while (true) {                                     // :1166
    $node = $node->getParent();
    if ($node->getPath() === $basePath) break;
    $nodes[] = $node;
}
...
foreach ($nodes as $node) {
    $getShares = $this->getFormattedShares($owner, $node, false, true);   // :1181
```

`getFormattedShares` is declared at `:1041`:

```php
private function getFormattedShares(
    string $viewer, $node = null, bool $sharedWithMe = false,
    bool $reShares = false, bool $subFiles = false, bool $includeTags = false,
): array
```

The call binds `$viewer` to the owner, sets `$subFiles = false` and `$reShares = true`, which
reaches `ShareManager::getSharesBy` with the reshares flag set.

### 3. The provider applies no uid filter in this combination (`DefaultShareProvider.php:739-755`)

```php
if ($reshares === false) {
    $qb->andWhere($qb->expr()->eq('uid_initiator', $qb->createNamedParameter($userId)));   // :740
} else {
    if ($node === null) {                                                                  // :742
        $qb->andWhere($qb->expr()->orX(
            $qb->expr()->eq('uid_owner', $qb->createNamedParameter($userId)),
            $qb->expr()->eq('uid_initiator', $qb->createNamedParameter($userId))
        ));
    }
}

if ($node !== null) {                                                                      // :753
    $qb->andWhere($qb->expr()->eq('file_source', $qb->createNamedParameter($node->getId())));
}
```

The uid constraint is added under exactly two conditions: `$reshares === false`, or
`$reshares === true` **and** `$node === null`. This call satisfies neither. It passes
`$reshares = true` and always supplies a node, so the query is constrained by `file_source`
alone. Because the viewer is the owner, the row set is every share on that ancestor.

### 4. This is the only read path without the check

`canAccessShare()` is declared at `:1493` and called from `:503`, `:547`, `:850`, `:1254`,
`:1466` and `:2151`. `getInheritedShares` is the single share reading path in that controller
that never calls it.

Line numbers come from the files inside the official image: `ShareAPIController.php` md5
`609d801db45de0e477d4f4c0dc9a0c5a`, `DefaultShareProvider.php` md5
`3def5f73c8bd32dfbd5376f4335cf844`. Both are byte identical to the 35.0.3 tag.

## Verified end-to-end output

Four accounts on a fresh instance. `alice` owns `/A` and `/A/C`. `bob` receives `/A/C` with
`permissions=17` (READ|SHARE). `carol` receives `/A` with `permissions=1` and a note marker.

```
[step 2] alice shares /A/C with bob, permissions=17
  {"ocs":{"meta":{"status":"ok","statuscode":200},"data":{"id":"1","share_with":"bob","permissions":17,...}}}

[step 3] alice shares /A with carol, permissions=1, note=MARKER-Q3-budget
  {"ocs":{"meta":{"status":"ok","statuscode":200},"data":{"id":"2","share_with":"carol","note":"MARKER-Q3-budget",...}}}

[step 4] bob GET /shares?path=/A
  {"ocs":{"meta":{"status":"failure","statuscode":404,
   "message":"Wrong path, file\/folder does not exist"},"data":[]}}

[step 5] bob GET /shares/inherited?path=/C
  {"ocs":{"meta":{"status":"ok","statuscode":200},"data":[
    {"id":"2","uid_owner":"alice","share_with":"carol","note":"MARKER-Q3-budget",
     "permissions":1,"file_target":"/A","storage_id":"home::alice",
     "share_with_displayname_unique":"carol","token":null,"via_path":"/C",...}]}}
```

Step 4 and step 5 are the same user against the same folder. The 404 proves he cannot open
`/A`; the 200 proves he reads carol's record on it anyway.

Caching is ruled out: deleting share `2` makes step 5 return `data: []`, and recreating it
with `note=MARKER-Q3-RESTORED` makes that new note appear immediately (see
`evidence/3-cache-ruled-out.png`).

## Reproduction

```bash
bash poc/exploit.sh
```

The script provisions the container, creates four accounts, builds the folder structure,
creates both shares, and prints each request next to its real response. Runtime is about two
minutes. Docker is the only requirement; the container is removed on exit.

Four screenshots in `evidence/`, each showing the command and the raw response in the same
frame: the 404, the leak, the cache control, and the link-share case.

## Impact boundary

Checked and deliberately excluded from the claim:

- File contents are not returned. The endpoint returns share records, not file bodies.
- Link tokens are not returned. For a public link on the ancestor, `token`, `url` and
  `password` are null, so the recipient learns a link exists without being able to use it.
- No write primitive. `can_edit` and `can_delete` are false, and the endpoint has no
  mutating variant.

This is not privilege escalation. It is disclosure of access-control metadata across a
boundary the recipient otherwise cannot cross.

## Fix

In the loop at `:1181`, filter each formatted entry before appending it:

```php
foreach ($getShares as $share) {
    if (!$this->canAccessShare($share)) {
        continue;
    }
    $shares[] = $share;
}
```

That is what the other six reading paths already do.

A second option fixes the source of the gap: in `DefaultShareProvider.php:741`, apply the
owner/initiator constraint also when a node is supplied. That changes behaviour for every
caller passing `$reshares = true` with a node, so it needs the full sharing test suite first.

## Verification limits

- Tested only against 35.0.3. Earlier releases were not run; the endpoint's introduction
  version is inferred from the changelog, not tested.
- sqlite backend only. The provider query is backend independent, but mysql and postgres
  were not exercised.
- No external storage and no group-folder setup was tested. `getInheritedShares` has an
  owner-correction branch for external storage that this run did not reach.
- Group shares were not tested. `canAccessShare($share, false)` has a group-check toggle
  that the fix above does not use.
- A read-only recipient triggers an uncaught `SharingRightsException` and gets HTTP 500 with
  `statuscode 996` instead of a 403. Noted as evidence the guard is enforced; not claimed as
  a separate issue.

## Timeline

- 2026-12-08 — issue identified during source review of 35.0.3
- 2026-12-08 — reproduced on a fresh local instance, negative controls verified
- 2026-12-08 — this repository published
- pending — vendor notification
