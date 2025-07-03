# Frequently Asked Questions (FAQ)

### How do I reset my database?

To reset your database, you can delete the database file (e.g., `inventory.db` for SQLite) and run the setup wizard again:

```bash
inv setup
```

**Warning:** This will permanently delete all your data.

### Can I use this CLI on multiple computers?

Yes, you can use the CLI on multiple computers by configuring it to use a central PostgreSQL database. You will need to provide the same database credentials on each computer.

### How do I backup my data?

You can use the `inv backup-database` command to create a backup of your database.

```bash
inv backup-database
```

This will create a compressed backup file in your home directory.
