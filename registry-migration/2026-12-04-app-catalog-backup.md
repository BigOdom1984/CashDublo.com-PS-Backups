# Central app-catalog backup

- Migration ID: CD-APP-CATALOG-2026-12-04-cashdublo-com-ps-backups
- Source repository: BigOdom1984/ai2ai_sync
- Source file: `catalog/apps.sql`
- Source commit: 39754156d2a2803fca93c01ed28c27ac99a70f0c
- Source blob SHA: 58456701002efe09878c83084c7b5640b6a4efc0
- Source table: `apps`
- Destination repository: BigOdom1984/CashDublo.com-PS-Backups
- Copy status: VERIFIED — all 26 catalog fields independently read back and matched on 2026-12-04

This file preserves the exact structured app-catalog values formerly held centrally. It is a migration backup, not a claim that the repository's complete requirements, feature history, manuals, or changelog have been migrated. The central SQL record must remain until the destination copy is read back and reconciled.

```json
{
  "source": {
    "repository": "BigOdom1984/ai2ai_sync",
    "file": "catalog/apps.sql",
    "commit": "39754156d2a2803fca93c01ed28c27ac99a70f0c",
    "blob_sha": "58456701002efe09878c83084c7b5640b6a4efc0",
    "table": "apps"
  },
  "records": [
    {
      "slug": "cashdublo-com-ps-backups",
      "display_name": "CashDublo.com-PS-Backups",
      "repo": "CashDublo.com-PS-Backups",
      "version": null,
      "build_number": null,
      "status": null,
      "description": "The safety copies, kept apart on purpose. CashDublo Website Backups holds the backup copies of the CashDublo website, stored separately from the live site so the working site is never the only copy in existence. If the live site is ever lost or damaged, this standing record is where a clean copy of it survives, ready to restore from.",
      "platforms": "Android",
      "category": "app",
      "price_model": null,
      "price": null,
      "trial_length": null,
      "updates_feed_slug": null,
      "notes": "No description on record; words still to be drafted from its README.",
      "modules": null,
      "creation_date": null,
      "first_code_at": null,
      "last_code_at": "2026-11-25T13:53:59Z",
      "icon": null,
      "tagline": "the backup copies of the CashDublo website, kept apart from the live site repo.",
      "get_links": "{\"web_store\": \"https://bigodom1984-github-io.pages.dev/store/app.html?app=cashdublo-com-ps-backups\"}",
      "whats_new": null,
      "form_factors": null,
      "subcategories": null,
      "families": "Android",
      "input_methods": null
    }
  ]
}
```
