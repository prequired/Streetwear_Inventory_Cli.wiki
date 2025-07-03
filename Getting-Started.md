# Getting Started

This guide will walk you through the installation and initial setup of the Streetwear Inventory CLI.

## Prerequisites

Before you begin, ensure you have the following installed:

*   Python 3.8 or higher
*   `pip` (Python's package installer)

## Installation

You can install the Streetwear Inventory CLI using `pip`:

```bash
pip install streetwear-inventory-cli
```

This will download and install the latest version of the CLI and its dependencies.

## Initial Setup

After installation, the first thing you should do is run the setup wizard. This will create a configuration file and set up the database.

```bash
inv setup
```

The wizard will guide you through the following steps:

1.  **Database Configuration:** Choose between SQLite (for single-user setups) and PostgreSQL (for multi-user or larger setups).
2.  **Configuration File:** A `config.yaml` file will be created in your home directory.
3.  **Database Initialization:** The necessary tables will be created in the database.

Once the setup is complete, you can verify the installation by running:

```bash
inv --version
```

This should display the installed version of the CLI. You are now ready to start using the Streetwear Inventory CLI!
