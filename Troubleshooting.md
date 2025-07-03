# Troubleshooting

This page lists common issues and their solutions.

### `Command not found: inv`

This error means that the CLI was not installed correctly or that the installation directory is not in your system's `PATH`.

**Solution:**

1.  Ensure that you have installed the CLI using `pip install streetwear-inventory-cli`.
2.  Verify that the installation directory is in your `PATH`. You can find the installation directory by running `pip show streetwear-inventory-cli`.

### `Database connection failed`

This error indicates that the CLI cannot connect to the database.

**Solution:**

1.  Run `inv test-connection` to get more detailed information about the error.
2.  Check your `config.yaml` file to ensure that the database credentials are correct.
3.  If you are using PostgreSQL, ensure that the database server is running and accessible from your computer.
