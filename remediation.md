# Remediation

Two options. Option A is the minimal change that closes this path. Option B fixes the
underlying filter semantics so the same pattern cannot reappear in a future caller.

## Option A: filter each formatted share in `getInheritedShares` (recommended)

In `apps/files_sharing/lib/Controller/ShareAPIController.php`, the return of
`getFormattedShares()` at line 1181 is currently appended without any per-share check.

Before:

```php
foreach ($nodes as $node) {
    $getShares = $this->getFormattedShares($owner, $node, false, true);
    foreach ($getShares as $share) {
        $shares[] = $share;
    }
}
```

After:

```php
foreach ($nodes as $node) {
    $getShares = $this->getFormattedShares($owner, $node, false, true);
    foreach ($getShares as $share) {
        // The ancestor walk runs as the real owner, so the provider returns every
        // share on that node. Keep only what the requesting user may actually see.
        if (!$this->canAccessShare($share)) {
            continue;
        }
        $shares[] = $share;
    }
}
```

This mirrors what the other six reading paths in the controller already do and needs no
change to `DefaultShareProvider`. Note that the reshare recipient legitimately needs to see
the share they received, so the check must run per formatted entry, not once on the node.

## Option B: make the provider filter explicit about the caller

In `lib/private/Share20/DefaultShareProvider.php`, the `else` branch at line 741 only
constrains the query when `$node === null`. When a node is supplied together with
`$reshares = true`, the notion of "reshares owned by this user" silently degrades to "all
shares on this node".

Before:

```php
if ($reshares === false) {
    $qb->andWhere($qb->expr()->eq('uid_initiator', $qb->createNamedParameter($userId)));
} else {
    if ($node === null) {
        $qb->andWhere(
            $qb->expr()->orX(
                $qb->expr()->eq('uid_owner', $qb->createNamedParameter($userId)),
                $qb->expr()->eq('uid_initiator', $qb->createNamedParameter($userId))
            )
        );
    }
}
```

After:

```php
if ($reshares === false) {
    $qb->andWhere($qb->expr()->eq('uid_initiator', $qb->createNamedParameter($userId)));
} else {
    // Reshares are shares where this user is owner or initiator. This holds for a node
    // query as well; dropping the condition here returned every share on the node.
    $qb->andWhere(
        $qb->expr()->orX(
            $qb->expr()->eq('uid_owner', $qb->createNamedParameter($userId)),
            $qb->expr()->eq('uid_initiator', $qb->createNamedParameter($userId))
        )
    );
}
```

Option B changes behaviour for every caller that passes `$reshares = true` together with a
node, so it needs the full sharing test suite to run before it ships. Option A is scoped to
the vulnerable route and is safe for a point release.

## Verification after patching

1. Rebuild and recreate the container, or apply the patch inside a running instance.
2. Repeat the PoC. Step 6 of `poc/nextcloud-repro.sh` must return `data: []` for `bob`,
   while carol still sees her own share through `GET /shares` when authenticated as carol.
3. Confirm the legitimate case still works: create a share on `/A/C` between two third
   parties and check that a user who does hold access to `/A` still receives that ancestor
   entry.
