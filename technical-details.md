# Technical Details

## Affected component

| Item | Value |
|---|---|
| Vendor | Nextcloud |
| Product | Nextcloud Server |
| Version | 35.0.3 (`$OC_Version = array(35,0,3,2)`) |
| Component | `files_sharing` (shipped app, enabled by default) |
| File | `apps/files_sharing/lib/Controller/ShareAPIController.php` |
| Function | `getInheritedShares()` at line 1127 |
| Route | `GET /ocs/v2.php/apps/files_sharing/api/v1/shares/inherited?path=<path>` |
| CWE | CWE-862 Missing Authorization |
| CVSS 3.1 | `AV:N/AC:L/PR:L/UI:N/S:U/C:L/I:N/A:N` (4.3) |

Line numbers were taken from the file shipped inside the official `nextcloud:apache` image
(`/usr/src/nextcloud/...`, md5 `609d801db45de0e477d4f4c0dc9a0c5a` for the controller and
`3def5f73c8bd32dfbd5376f4335cf844` for the provider). Both files are identical to the 35.0.3
tag, so the numbers are stable for this release.

## Source location

```php
// apps/files_sharing/lib/Controller/ShareAPIController.php:1127
public function getInheritedShares(string $path): DataResponse {
    // ...
    $node = $userFolder->get($path);
    // ...
    if (!($node->getPermissions() & Constants::PERMISSION_SHARE)) {   // :1139
        throw new SharingRightsException($this->l->t('no sharing rights on this item'));
    }
    // initiate real owner.
    $owner = $node->getOwner()->getUID();                             // :1147
    // ...
    // generate node list for each parent folders
    while (true) {                                                    // :1166
        $node = $node->getParent();
        if ($node->getPath() === $basePath) {
            break;
        }
        $nodes[] = $node;
    }
    // ...
    foreach ($nodes as $node) {                                       // :1180
        $getShares = $this->getFormattedShares($owner, $node, false, true);   // :1181
```

`getFormattedShares` is declared at line 1041:

```php
private function getFormattedShares(
    string $viewer,
    $node = null,
    bool $sharedWithMe = false,
    bool $reShares = false,
    bool $subFiles = false,
    bool $includeTags = false,
): array {
```

So the call at `:1181` means `$viewer = $owner`, `$sharedWithMe = false`, `$reShares = true`,
`$subFiles = false`. It therefore reaches `getSharesFromNode($owner, $node, true)` and then
`ShareManager::getSharesBy($viewer = $owner, ..., $reShares = true)`.

## The gap in the provider

```php
// lib/private/Share20/DefaultShareProvider.php:739
if ($reshares === false) {
    $qb->andWhere($qb->expr()->eq('uid_initiator', $qb->createNamedParameter($userId)));   // :740
} else {
    if ($node === null) {                                                                  // :742
        $qb->andWhere(
            $qb->expr()->orX(
                $qb->expr()->eq('uid_owner', $qb->createNamedParameter($userId)),
                $qb->expr()->eq('uid_initiator', $qb->createNamedParameter($userId))
            )
        );                                                                                 // :743-748
    }
}                                                                                          // :751

if ($node !== null) {                                                                      // :753
    $qb->andWhere($qb->expr()->eq('file_source', $qb->createNamedParameter($node->getId())));  // :754
}
```

The uid constraint is added on exactly two conditions: `$reshares === false`, or
`$reshares === true` **and** `$node === null`. `getInheritedShares` satisfies neither. It
passes `$reShares = true` and always supplies a node (the ancestor), so the query is
constrained by `file_source` alone. Because `$viewer` is the real owner, the row set is
every share that exists on that ancestor, not the subset the calling user is allowed to see.

The endpoint then formats each row through `formatShare()` and returns it, which is why the
response carries `share_with`, `share_with_displayname_unique`, `note`, `label`,
`permissions`, `expiration`, `file_target`, `storage_id` and the ancestor's `item_source`.

## Authorization check absent on this path only

`canAccessShare()` is declared at `:1493` and is invoked from `:503`, `:547`, `:850`,
`:1254`, `:1466` and `:2151`. `getInheritedShares` is the only share reading path in the
controller that never calls it. Every other route that returns a share object filters it
first.

`getSharesInDir()` is not affected: although it also passes `$reShares = true`, it iterates
sub-files of a folder the caller already had to open, and the ancestor walk used here is not
part of it.

## Precondition and reachability

Line `:1139` requires `PERMISSION_SHARE` on the node. A recipient who only holds a read-only
share is rejected there, which was verified by a separate account `dave`
(`permissions=1`): the request terminates before the share lookup and returns `HTTP 500`
(`statuscode 996`, uncaught `SharingRightsException`) instead of a 403. This is noted only as
proof that the guard is enforced; it is not part of this report.

The attacker must therefore be a recipient of a share that was granted the reshare bit. That
is a normal collaborative setting and is not an administrative privilege.

## Effects intentionally excluded

- File contents are not returned. The endpoint returns share records, not file bodies.
- Link tokens are not returned. For a link share on the ancestor, `token`, `url` and
  `password` all come back `null`, so the recipient learns that a public link exists without
  being able to use it.
- No write primitive. `can_edit` and `can_delete` are `false` throughout, and the endpoint has
  no mutating variant.
