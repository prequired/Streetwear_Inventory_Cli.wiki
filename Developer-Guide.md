# Developer Guide

This guide provides information for developers who want to contribute to the Streetwear Inventory CLI or use its API.

## Project Architecture

The Streetwear Inventory CLI is a Python application built on the following technologies:

*   **Click:** For the command-line interface.
*   **SQLAlchemy:** For the database object-relational mapper (ORM).
*   **PyYAML:** For configuration management.
*   **Pillow:** For image manipulation.
*   **Flask:** For the REST API.

[Diagram: High-level architecture diagram showing the interaction between the CLI, database, and API.]

## Contributing

We welcome contributions from the community! Please see the [CONTRIBUTING.md](https://github.com/prequired/Streetwear_Inventory_Cli/blob/main/CONTRIBUTING.md) file for guidelines on how to contribute to the project.

## Development Setup

To set up a development environment, follow these steps:

1.  Clone the repository:
    ```bash
    git clone https://github.com/prequired/Streetwear_Inventory_Cli.git
    ```
2.  Install the dependencies, including the development dependencies:
    ```bash
    pip install -e .[dev]
    ```
3.  Run the tests to ensure that everything is set up correctly:
    ```bash
    pytest
    ```
