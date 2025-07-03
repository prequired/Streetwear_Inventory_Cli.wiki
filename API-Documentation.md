# API Documentation

This page provides a complete reference for the REST API.

## Authentication

The API does not require authentication by default. However, you can enable authentication by setting the `api_key` in your `config.yaml` file.

## Endpoints

### `GET /api/items`

Returns a list of all items in the inventory.

*   **Query Parameters:**
    *   `brand`: Filter by brand.
    *   `name`: Filter by name.
    *   `size`: Filter by size.
    *   `status`: Filter by status.

### `GET /api/items/<item_id>`

Returns the details of a specific item.

### `POST /api/items`

Adds a new item to the inventory.

*   **Request Body:** A JSON object containing the item's details.

### `PUT /api/items/<item_id>`

Updates an existing item.

*   **Request Body:** A JSON object containing the updated details.

### `DELETE /api/items/<item_id>`

Deletes an item from the inventory.

*This is a summary of the main endpoints. For a complete list of endpoints and their parameters, please refer to the [[API Command Reference]].*
