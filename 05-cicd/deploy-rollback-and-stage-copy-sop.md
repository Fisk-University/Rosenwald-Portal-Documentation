# CICD-005: Deploy, Roll Back, and Copy Stage to Production

## Purpose

This SOP covers the two roads by which changes reach the live site:

1. **Code**: the theme and the custom modules are deployed from their Git repositories with one shared pattern, and rolled back the same way.
2. **Content**: items, pages and settings are entered on stage and copied to production with a choosable copy script.

The copy needs special care. Some values in the database are specific to stage, such as stage's web address or its analytics ID. A plain copy carries them to production, and each one becomes a broken link or wrong setting on the live site. The copy script described here rewrites or skips those values, and a rehearsal proves the result before production is touched.

## Applies To

- The Omeka S theme and every custom module deployed with tag-based GitHub Actions
- Stage to production database copies
- Institutions replicating this setup

## Maintainer

RWCF Engineers

## Last Updated

2026-12-10

---

## 1. Prerequisites

| Requirement | Description |
|------------|-------------|
| **Access Level** | Push rights on each repository (to create tags). Root on the stage server, through SSM or SSH, for the copy. |
| **Dependencies** | A self-hosted GitHub runner allowed to send SSM commands to the servers. Database credentials stored in AWS Secrets Manager, one secret per environment. |
| **Tools** | Git, GitHub CLI (`gh`), `mysql` and `mysqldump` clients, `jq`, AWS CLI v2 on the stage server |
| **Data Needed** | The previous release tag of anything you deploy, so you know what to roll back to |

---

## 2. Deploying Code

### 2.1 One Pattern for Every Repository

The theme and each module use the same deploy. Only the repository name and type (theme or module) differ.

| Step | What happens |
|------|--------------|
| Trigger | Pushing a tag `v{major}.{minor}.{patch}-{dev\|stage\|prod}` |
| Package | The runner zips the tagged code and stores it in S3 |
| Deliver | An SSM command on the target server downloads it into a **new temporary folder for that deploy only** (`mktemp -d`), and deletes the folder when the command ends, pass or fail |
| Back up | The current theme or module folder is copied aside before anything changes |
| Install | Files are copied into place. For modules, Omeka's recorded version is updated, the same as clicking "Upgrade" in the admin |
| Validate | Required files exist (`module.ini` or `theme.ini`, templates), and Apache's error log shows no fatal errors |
| Automatic rollback | If a validation fails, the backed-up folder is put back and the run fails |

> **Why a new temporary folder for each deploy:** the first version unpacked every module into the same shared folder, which was never emptied. Files from one module ended up inside another and silently overrode its templates. Give every deploy its own folder.

> **Note:** deploys copy files in but don't remove files deleted from the repository. Remove those from the server by hand, and keep a list of what you removed.

### 2.2 Deploy

Always go dev, then stage, then prod, with the same version number:

```bash
git tag v1.4.2-dev && git push origin v1.4.2-dev
# check dev, then:
git tag v1.4.2-stage && git push origin v1.4.2-stage
# check stage, get approval, then:
git tag v1.4.2-prod && git push origin v1.4.2-prod
```

### 2.3 Roll Back

A rollback is a re-deploy of the previous tag. You don't need a new tag or new code.

1. Find the previous tag's run:
   ```bash
   gh run list --workflow deploy.yml --json databaseId,headBranch,conclusion \
     -q '.[] | select(.headBranch|endswith("-prod")) | "\(.headBranch) \(.databaseId) \(.conclusion)"' | head -3
   ```
2. Re-run it:
   ```bash
   gh run rerun <run id of the previous tag>
   ```
3. Verify (section 4). To go forward again, re-run the newer tag's run.

> **Modules stay switched on after a rollback.** Omeka deactivates a module only when the files are a **higher** version than its database record, never a lower one. The upgrade step reports "No upgrade needed" and the module keeps working. Don't roll back across a release that changed the database (for example, added a table) without restoring the database too.

---

## 3. Copying Stage to Production

### 3.1 Why Not Copy the Whole Database

A full copy replaces everything on production, including:

- Users and passwords
- Login sessions
- Analytics settings
- Production-only edits made since the last copy

The copy script instead copies **groups** of tables you choose, and nothing else.

| Group | Covers |
|-------|--------|
| `CONTENT` | Items, item sets, media, metadata, vocabularies, templates, assets |
| `PAGES` | Sites, pages, blocks, navigation, site settings |
| `GLOBAL_SETTINGS` | Omeka's global settings |
| `USERS` | `keep`, `status` (roles and active/inactive only) or `copy` |
| `ACTIVITY` | Activity log, jobs, import history, login sessions |
| `MODULE_LIST` | Omeka's list of installed modules |

A table that isn't in any group stops the script. That usually means a new module, which has to be placed in a group first.

### 3.2 Stage-Only Values

List every value that differs between stage and production in the copy's settings file, not in the script. To build the list, compare the two databases:

- **Addresses:** search every text column for stage's host name and any path prefix that only works on stage.
- **Settings:** compare global settings, site settings and theme settings by name. Compare a hash of each value, not the value itself, so no secret is printed.
- **Asset numbers:** logos and favicons point at asset IDs, which differ between environments.

The Rosenwald list, as an example:

```ini
# Text rewritten in every copied table, stage form => prod form, in order.
# The JSON form (\/ instead of /) is rewritten too.
REWRITE=https://stage.example.edu => https://www.example.edu
REWRITE=http://stage.example.edu => https://www.example.edu
REWRITE=stage.example.edu => www.example.edu
REWRITE=/omeka-s/ => /

# Settings production always keeps, even when their group is copied.
#   name = site setting, theme:name = a value inside the theme settings, global:name = global setting
PROD_ONLY_SETTINGS=theme:ga_measurement_id theme:analytics_events

# Settings holding an asset number. Production keeps its own unless CONTENT is copied too.
ASSET_SETTINGS=favicon theme:logo theme:footer_logo_1 theme:footer_logo_2 theme:share_image
```

Some stage-only things live outside the database and are never copied, so leave them out of the list:

- Stage's password (Apache authentication)
- Stage's search-engine block
- Configuration files

> **Never rewrite PHP-serialized text with search and replace.** Each string in it stores its length, so changing the text corrupts it. The script refuses to copy when a stage value is found in serialized text. Omeka S stores its data as JSON, so this should not happen.

### 3.3 Procedure

Run on the stage server as root.

1. **Choose what to copy.** Edit `copy-settings.conf`: set each group to `yes` or `no`.
2. **Preview.** This writes to neither database:
   ```bash
   sudo ./db-copy.sh preview
   ```
   It shows what production would look like afterwards:
   - items, pages, settings, users and modules that would change
   - edits made on production more recently than on stage
   - how many rows hold a stage value
   - which settings production keeps
3. **Rehearse.** This copies into a scratch database on **stage's** database server, applies the rewrites and kept settings, and runs every check:
   ```bash
   sudo ./db-copy.sh rehearse
   ```
   Production is only read, to fetch the settings it keeps. The scratch database is removed at the end. Continue only if it ends with `REHEARSAL PASSED`.
4. **Copy.** Type `COPY TO PROD` when asked:
   ```bash
   sudo ./db-copy.sh run
   ```
   The script:
   1. Takes a "before" snapshot of production.
   2. Makes a full production backup, locally and in S3.
   3. Copies the chosen tables.
   4. Rewrites stage values and puts back production's kept settings.
   5. Runs the checks.
   6. Restores the backup automatically if any check fails.
   7. Writes a plain-language list of what changed.

---

## 4. Validation / Verification

**After a deploy or rollback:**

| Validation Step | Command / Action | Expected Result |
|----------------|------------------|-----------------|
| Version on the server | `grep ^version config/module.ini` (or `config/theme.ini`) | The tag's version |
| Module still on | Omeka admin, Modules | Active, no "upgrade" or "error" badge |
| Pages | Home, search, item sets and login | 200, no errors |
| Error log | `sudo tail /var/log/apache2/error.log` | No new errors |
| Leftovers | `ls -d /tmp/<deploy temp prefix>*` | Nothing left |

**After a copy (automatic checks):**

| Check | Expected Result |
|-------|-----------------|
| Copied tables | Match stage exactly. Rewritten tables have stage's row count. Login sessions aren't compared, since they change while the copy runs. |
| Stage values | None left in the copied tables (and, in a rehearsal, none in the whole database) |
| Kept settings | Equal production's values from before the copy |
| Links between tables | No new broken foreign keys |
| Administrators | At least one active global admin; every user has a role |

---

## 5. Rollback Procedure

- **Code:** re-run the previous tag's deploy (section 2.3).
- **Copy, automatic:** a failed check restores production's backup by itself.
- **Copy, by hand later:** restore the backup the run printed (`omeka_prod_backup_<time>.sql.gz`) by following `backup-restore.md`.

---

## 6. Change History

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | 2026-12-10 | LaTaevia Berry | Initial SOP: shared deploy pattern, tested rollback, choosable stage to production copy with stage-only values and rehearsal |

---

## 7. Related Documents

- `environments.md`: environments and promotion flow
- `backup-restore.md`: backups and restores
- `deployment-checklist.md`: pre-deployment checks

---

*This document is part of the Rosenwald Fund Collections documentation suite.*
