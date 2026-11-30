---
description: Reference documentation for the Shopfront API GET /v1/products endpoint.
---

# Shopfront API

This page describes the `GET /v1/products` endpoint of the Shopfront API, including its query parameters for searching and sorting products.

## GET /v1/products

Retrieves a list of products.

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `search` | `string` | Optional | None | Matches product names, case insensitive. |
| `sort` | `string` | Optional | `newest` | Sorts products. Allowed values: `newest`, `price_asc`, `price_desc`. |

## Related

- [REST API](/connect-data/reference/rest-api)
