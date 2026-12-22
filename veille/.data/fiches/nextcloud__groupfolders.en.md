# nextcloud/groupfolders

> **Nextcloud application** for administrator-managed shared folders, for groups and teams.

## The problem
Shares created by each user scatter team files and their permissions.

## What it actually does
Creates folders with a quota, accessible to groups, users or teams.
Manages fine-grained per-file permissions, with its own trash bin and versions.
Local or object storage (S3, Swift), control through `occ`, REST API and WebDAV.

## How it is wired
```mermaid
flowchart TD
  AS["AdminSettings.vue"] --> SA["src/services/api.ts"]
  SA --> FC["FolderController.php"]
  FC --> FM["FolderManager.php"]
  FM --> MP["MountProvider.php"]
  MP --> AM["ACLManager.php"]
  MP --> TB["TrashBackend.php"]
```

## Trying it
```bash
npm ci
npm run build
occ groupfolders:list
```

## Cost and gotchas
You need a Nextcloud instance. The catalogue declares no license, but the SPDX header states AGPL-3.0 or later.
No history of member additions: all of the team's content is considered shared.

## What it is not
Not a standalone tool. An "allow" wins over a "deny" between advanced rules, which can be surprising.

## Alternatives
- Team folders: storage tied to a team, managed by the teams integration.

## For you
Keep an eye on it: useful if your team hosts its datasets on Nextcloud, off topic otherwise.
