# Recharge MCP Server - Tool Reference

This document provides comprehensive documentation for all 147 tools available in the Recharge MCP Server.

## Table of Contents

- [Overview](#overview)
- [Common Parameters](#common-parameters)
- [Address Management](#address-management)
- [Analytics](#analytics)
- [Bulk Operations](#bulk-operations)
- [Charge Management](#charge-management)
- [Checkout Management](#checkout-management)
- [Collection Management](#collection-management)
- [Customer Management](#customer-management)
- [Discount Management](#discount-management)
- [Metafield Management](#metafield-management)
- [Order Management](#order-management)
- [Payment Methods](#payment-methods)
- [Plans](#plans)
- [Customer Portal](#customer-portal)
- [Products](#products)
- [Shipping Rates](#shipping-rates)
- [Shop Management](#shop-management)
- [Subscriptions](#subscriptions)
- [Tax Lines](#tax-lines)
- [Webhooks](#webhooks)
- [Advanced Tools](#advanced-tools)

## Overview

| Category | Tools | Description |
|----------|-------|-------------|
| Address Management | 8 | CRUD operations for customer addresses |
| Analytics | 2 | Subscription and customer analytics |
| Bulk Operations | 3 | Mass update subscriptions and charges |
| Charge Management | 13 | Process, skip, refund, delay charges |
| Checkout Management | 5 | Create and process checkouts |
| Collection Management | 5 | Organize products into collections |
| Customer Management | 13 | Full customer lifecycle management |
| Discount Management | 12 | Create and apply discounts |
| Metafield Management | 5 | Store custom data on resources |
| Order Management | 6 | View and manage orders |
| Payment Methods | 3 | Manage customer payment methods |
| Plans | 10 | Manage subscription plans |
| Customer Portal | 2 | Create customer self-service sessions |
| Products | 2 | Retrieve product information |
| Shipping Rates | 5 | Configure shipping costs |
| Shop Management | 2 | Get and update shop settings |
| Subscriptions | 32 | Full subscription lifecycle management |
| Tax Lines | 2 | Access tax calculation details |
| Webhooks | 5 | Configure webhook notifications |
| Advanced Tools | 23 | One-times, store credits, bundles, etc. |

## Common Parameters

### API Key Override

All tools accept an optional `api_key` parameter to override the default server API key. This enables multi-tenant setups where different requests use different API keys.

### Pagination

Most list operations support:
- `limit` (number, 1-250): Maximum number of results to return
- `page` (number): Page number for pagination

### Date Format

All date parameters use ISO 8601 format:
- Date only: `YYYY-MM-DD` (e.g., `2024-01-15`)
- Full timestamp: `YYYY-MM-DDTHH:mm:ssZ` (e.g., `2024-01-15T10:30:00Z`)

---

## Address Management

### recharge_get_addresses

Retrieve a list of addresses from Recharge.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| page | number | No | Page number |
| customer_id | string | No | Filter by customer ID |
| api_key | string | No | Override default API key |

### recharge_get_address

Retrieve a specific address by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address_id | string | Yes | The address ID |
| api_key | string | No | Override default API key |

### recharge_create_address

Create a new address for a customer.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| customer_id | string | Yes | The customer ID |
| first_name | string | Yes | First name |
| last_name | string | Yes | Last name |
| address1 | string | Yes | Street address line 1 |
| city | string | Yes | City |
| province | string | Yes | State/province |
| country_code | string | Yes | Country code (e.g., US) |
| zip | string | Yes | Postal code |
| address2 | string | No | Street address line 2 |
| phone | string | No | Phone number |
| api_key | string | No | Override default API key |

### recharge_update_address

Update an existing address.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address_id | string | Yes | The address ID |
| first_name | string | No | First name |
| last_name | string | No | Last name |
| address1 | string | No | Street address line 1 |
| address2 | string | No | Street address line 2 |
| city | string | No | City |
| province | string | No | State/province |
| country_code | string | No | Country code |
| zip | string | No | Postal code |
| phone | string | No | Phone number |
| api_key | string | No | Override default API key |

### recharge_delete_address

Delete an address.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address_id | string | Yes | The address ID |
| api_key | string | No | Override default API key |

### recharge_validate_address

Validate an address.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address1 | string | Yes | Street address line 1 |
| city | string | Yes | City |
| province | string | Yes | State/province |
| country_code | string | Yes | Country code |
| zip | string | Yes | Postal code |
| api_key | string | No | Override default API key |

### recharge_get_address_subscriptions

Retrieve subscriptions for a specific address.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address_id | string | Yes | The address ID |
| limit | number | No | Results per page (1-250) |
| status | string | No | Filter by status: `active`, `cancelled`, `expired` |
| api_key | string | No | Override default API key |

### recharge_get_address_charges

Retrieve charges for a specific address.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address_id | string | Yes | The address ID |
| limit | number | No | Results per page (1-250) |
| status | string | No | Filter by charge status |
| api_key | string | No | Override default API key |

---

## Analytics

### recharge_get_subscription_analytics

Retrieve subscription analytics.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| start_date | string | No | Start date (YYYY-MM-DD) |
| end_date | string | No | End date (YYYY-MM-DD) |
| api_key | string | No | Override default API key |

### recharge_get_customer_analytics

Retrieve customer analytics.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| start_date | string | No | Start date (YYYY-MM-DD) |
| end_date | string | No | End date (YYYY-MM-DD) |
| api_key | string | No | Override default API key |

---

## Bulk Operations

### recharge_bulk_update_subscriptions

Bulk update multiple subscriptions.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscriptions | array | Yes | Array of subscription updates |
| api_key | string | No | Override default API key |

Each subscription object in the array:
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| id | string | Yes | Subscription ID |
| quantity | number | No | New quantity |
| next_charge_scheduled_at | string | No | New charge date (ISO 8601) |
| order_interval_frequency | string | No | New frequency |
| order_interval_unit | string | No | New unit: `day`, `week`, `month` |

### recharge_bulk_skip_charges

Bulk skip multiple charges.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| charge_ids | array | Yes | Array of charge IDs to skip |
| api_key | string | No | Override default API key |

### recharge_bulk_unskip_charges

Bulk unskip multiple charges.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| charge_ids | array | Yes | Array of charge IDs to unskip |
| api_key | string | No | Override default API key |

---

## Charge Management

### recharge_get_charges

Retrieve a list of charges.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| page | number | No | Page number |
| customer_id | string | No | Filter by customer ID |
| subscription_id | string | No | Filter by subscription ID |
| status | string | No | Filter by status |
| api_key | string | No | Override default API key |

### recharge_get_charge

Retrieve a specific charge by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| charge_id | string | Yes | The charge ID |
| api_key | string | No | Override default API key |

### recharge_create_charge

Create a new charge.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address_id | string | Yes | The address ID |
| line_items | array | Yes | Array of line items |
| api_key | string | No | Override default API key |

### recharge_update_charge

Update an existing charge.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| charge_id | string | Yes | The charge ID |
| line_items | array | No | Updated line items |
| api_key | string | No | Override default API key |

### recharge_delete_charge

Delete a charge.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| charge_id | string | Yes | The charge ID |
| api_key | string | No | Override default API key |

### recharge_skip_charge

Skip a specific charge.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| charge_id | string | Yes | The charge ID |
| api_key | string | No | Override default API key |

### recharge_unskip_charge

Unskip a previously skipped charge.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| charge_id | string | Yes | The charge ID |
| api_key | string | No | Override default API key |

### recharge_process_charge

Process a specific charge.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| charge_id | string | Yes | The charge ID |
| api_key | string | No | Override default API key |

### recharge_refund_charge

Refund a specific charge.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| charge_id | string | Yes | The charge ID |
| amount | string | Yes | Amount to refund |
| reason | string | No | Reason for refund |
| api_key | string | No | Override default API key |

### recharge_delay_charge

Delay a specific charge.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| charge_id | string | Yes | The charge ID |
| date | string | Yes | New charge date (ISO 8601) |
| api_key | string | No | Override default API key |

### recharge_get_charge_line_items

Retrieve line items for a specific charge.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| charge_id | string | Yes | The charge ID |
| limit | number | No | Results per page (1-250) |
| api_key | string | No | Override default API key |

### recharge_update_charge_line_item

Update a charge line item.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| charge_id | string | Yes | The charge ID |
| line_item_id | string | Yes | The line item ID |
| quantity | number | No | New quantity |
| api_key | string | No | Override default API key |

### recharge_get_charge_attempts

Retrieve charge attempts for a specific charge.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| charge_id | string | Yes | The charge ID |
| limit | number | No | Results per page (1-250) |
| api_key | string | No | Override default API key |

---

## Checkout Management

### recharge_create_checkout

Create a new checkout.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| line_items | array | Yes | Array of line items |
| email | string | No | Customer email |
| api_key | string | No | Override default API key |

Each line item object:
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| variant_id | string | Yes | Product variant ID |
| quantity | number | Yes | Quantity |

### recharge_get_checkouts

Retrieve checkouts.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| api_key | string | No | Override default API key |

### recharge_get_checkout

Retrieve a specific checkout by token.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| checkout_token | string | Yes | The checkout token |
| api_key | string | No | Override default API key |

### recharge_update_checkout

Update an existing checkout.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| checkout_token | string | Yes | The checkout token |
| line_items | array | No | Updated line items |
| email | string | No | Customer email |
| api_key | string | No | Override default API key |

### recharge_process_checkout

Process a checkout to complete the purchase.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| checkout_token | string | Yes | The checkout token |
| api_key | string | No | Override default API key |

---

## Collection Management

### recharge_get_collections

Retrieve collections.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| api_key | string | No | Override default API key |

### recharge_get_collection

Retrieve a specific collection by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| collection_id | string | Yes | The collection ID |
| api_key | string | No | Override default API key |

### recharge_create_collection

Create a new collection.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| name | string | Yes | Collection name |
| description | string | No | Collection description |
| api_key | string | No | Override default API key |

### recharge_update_collection

Update an existing collection.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| collection_id | string | Yes | The collection ID |
| name | string | No | Collection name |
| description | string | No | Collection description |
| api_key | string | No | Override default API key |

### recharge_delete_collection

Delete a collection.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| collection_id | string | Yes | The collection ID |
| api_key | string | No | Override default API key |

---

## Customer Management

### recharge_get_customers

Retrieve a list of customers.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| page | number | No | Page number |
| email | string | No | Filter by email |
| created_at_min | string | No | Minimum creation date (ISO 8601) |
| created_at_max | string | No | Maximum creation date (ISO 8601) |
| api_key | string | No | Override default API key |

### recharge_get_customer

Retrieve a specific customer by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| customer_id | string | Yes | The customer ID |
| api_key | string | No | Override default API key |

### recharge_create_customer

Create a new customer.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| email | string | Yes | Customer email |
| first_name | string | No | First name |
| last_name | string | No | Last name |
| phone | string | No | Phone number |
| api_key | string | No | Override default API key |

### recharge_update_customer

Update an existing customer.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| customer_id | string | Yes | The customer ID |
| email | string | No | Customer email |
| first_name | string | No | First name |
| last_name | string | No | Last name |
| phone | string | No | Phone number |
| api_key | string | No | Override default API key |

### recharge_get_customer_addresses

Retrieve addresses for a specific customer.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| customer_id | string | Yes | The customer ID |
| limit | number | No | Results per page (1-250) |
| api_key | string | No | Override default API key |

### recharge_get_customer_subscriptions

Retrieve subscriptions for a specific customer.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| customer_id | string | Yes | The customer ID |
| limit | number | No | Results per page (1-250) |
| status | string | No | Filter by status: `active`, `cancelled`, `expired` |
| api_key | string | No | Override default API key |

### recharge_get_customer_orders

Retrieve orders for a specific customer.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| customer_id | string | Yes | The customer ID |
| limit | number | No | Results per page (1-250) |
| status | string | No | Filter by order status |
| api_key | string | No | Override default API key |

### recharge_get_customer_charges

Retrieve charges for a specific customer.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| customer_id | string | Yes | The customer ID |
| limit | number | No | Results per page (1-250) |
| status | string | No | Filter by charge status |
| api_key | string | No | Override default API key |

### recharge_get_customer_payment_sources

Retrieve payment sources for a specific customer.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| customer_id | string | Yes | The customer ID |
| limit | number | No | Results per page (1-250) |
| api_key | string | No | Override default API key |

### recharge_create_customer_payment_source

Create a new payment source for a customer.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| customer_id | string | Yes | The customer ID |
| payment_token | string | Yes | Payment token from provider |
| payment_type | string | Yes | Type of payment method |
| api_key | string | No | Override default API key |

### recharge_update_customer_payment_source

Update a customer payment source.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| customer_id | string | Yes | The customer ID |
| payment_source_id | string | Yes | The payment source ID |
| billing_address | object | No | Updated billing address |
| api_key | string | No | Override default API key |

### recharge_delete_customer_payment_source

Delete a customer payment source.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| customer_id | string | Yes | The customer ID |
| payment_source_id | string | Yes | The payment source ID |
| api_key | string | No | Override default API key |

---

## Discount Management

### recharge_get_discounts

Retrieve a list of discounts.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| page | number | No | Page number |
| status | string | No | Filter by status: `enabled`, `disabled` |
| api_key | string | No | Override default API key |

### recharge_get_discount

Retrieve a specific discount by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| discount_id | string | Yes | The discount ID |
| api_key | string | No | Override default API key |

### recharge_create_discount

Create a new discount.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| code | string | Yes | Discount code |
| value | number | Yes | Discount value |
| value_type | string | Yes | Type: `percentage` or `fixed_amount` |
| status | string | No | Status: `enabled` or `disabled` |
| usage_limit | number | No | Maximum uses |
| applies_to | string | No | Where applied: `checkout` or `recurring` |
| api_key | string | No | Override default API key |

### recharge_update_discount

Update an existing discount.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| discount_id | string | Yes | The discount ID |
| code | string | No | Discount code |
| value | number | No | Discount value |
| value_type | string | No | Type: `percentage` or `fixed_amount` |
| status | string | No | Status: `enabled` or `disabled` |
| usage_limit | number | No | Maximum uses |
| applies_to | string | No | Where applied: `checkout` or `recurring` |
| api_key | string | No | Override default API key |

### recharge_delete_discount

Delete a discount.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| discount_id | string | Yes | The discount ID |
| api_key | string | No | Override default API key |

### recharge_get_subscription_discounts

Retrieve discounts applied to a subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| limit | number | No | Results per page (1-250) |
| api_key | string | No | Override default API key |

### recharge_apply_subscription_discount

Apply a discount to a subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| discount_id | string | Yes | The discount ID |
| api_key | string | No | Override default API key |

### recharge_remove_subscription_discount

Remove a discount from a subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| discount_id | string | Yes | The discount ID |
| api_key | string | No | Override default API key |

### recharge_get_order_discounts

Retrieve discounts applied to an order.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| order_id | string | Yes | The order ID |
| limit | number | No | Results per page (1-250) |
| api_key | string | No | Override default API key |

### recharge_get_charge_discounts

Retrieve discounts applied to a charge.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| charge_id | string | Yes | The charge ID |
| limit | number | No | Results per page (1-250) |
| api_key | string | No | Override default API key |

### recharge_apply_charge_discount

Apply a discount to a charge.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| charge_id | string | Yes | The charge ID |
| discount_id | string | Yes | The discount ID |
| api_key | string | No | Override default API key |

### recharge_remove_charge_discount

Remove a discount from a charge.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| charge_id | string | Yes | The charge ID |
| discount_id | string | Yes | The discount ID |
| api_key | string | No | Override default API key |

---

## Metafield Management

### recharge_get_metafields

Retrieve metafields.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| owner_resource | string | No | Resource type: `customer`, `subscription`, `store` |
| owner_id | string | No | Resource ID |
| api_key | string | No | Override default API key |

### recharge_get_metafield

Retrieve a specific metafield by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| metafield_id | string | Yes | The metafield ID |
| api_key | string | No | Override default API key |

### recharge_create_metafield

Create a new metafield.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| namespace | string | Yes | Metafield namespace |
| key | string | Yes | Metafield key |
| value | string | Yes | Metafield value |
| value_type | string | Yes | Type: `string`, `integer`, `json_string` |
| owner_resource | string | Yes | Resource type: `customer`, `subscription`, `store` |
| owner_id | string | Yes | Resource ID |
| api_key | string | No | Override default API key |

### recharge_update_metafield

Update an existing metafield.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| metafield_id | string | Yes | The metafield ID |
| namespace | string | No | Metafield namespace |
| key | string | No | Metafield key |
| value | string | No | Metafield value |
| value_type | string | No | Type: `string`, `integer`, `json_string` |
| api_key | string | No | Override default API key |

### recharge_delete_metafield

Delete a metafield.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| metafield_id | string | Yes | The metafield ID |
| api_key | string | No | Override default API key |

---

## Order Management

### recharge_get_orders

Retrieve a list of orders.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| page | number | No | Page number |
| customer_id | string | No | Filter by customer ID |
| status | string | No | Filter by order status |
| created_at_min | string | No | Minimum creation date (ISO 8601) |
| created_at_max | string | No | Maximum creation date (ISO 8601) |
| api_key | string | No | Override default API key |

### recharge_get_order

Retrieve a specific order by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| order_id | string | Yes | The order ID |
| api_key | string | No | Override default API key |

### recharge_update_order

Update an existing order.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| order_id | string | Yes | The order ID |
| shipping_address | object | No | Updated shipping address |
| note | string | No | Order note |
| api_key | string | No | Override default API key |

### recharge_delete_order

Delete an order.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| order_id | string | Yes | The order ID |
| api_key | string | No | Override default API key |

### recharge_clone_order

Clone an existing order.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| order_id | string | Yes | The order ID to clone |
| api_key | string | No | Override default API key |

### recharge_get_order_line_items

Retrieve line items for a specific order.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| order_id | string | Yes | The order ID |
| limit | number | No | Results per page (1-250) |
| api_key | string | No | Override default API key |

---

## Payment Methods

### recharge_get_payment_methods

Retrieve payment methods.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| customer_id | string | No | Filter by customer ID |
| api_key | string | No | Override default API key |

### recharge_get_payment_method

Retrieve a specific payment method by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| payment_method_id | string | Yes | The payment method ID |
| api_key | string | No | Override default API key |

### recharge_update_payment_method

Update an existing payment method.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| payment_method_id | string | Yes | The payment method ID |
| billing_address | object | No | Updated billing address |
| api_key | string | No | Override default API key |

---

## Plans

### recharge_get_plans

Retrieve plans.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| page | number | No | Page number |
| api_key | string | No | Override default API key |

### recharge_get_plan

Retrieve a specific plan by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| plan_id | string | Yes | The plan ID |
| api_key | string | No | Override default API key |

### recharge_create_plan

Create a new plan.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| title | string | Yes | Plan title |
| description | string | No | Plan description |
| api_key | string | No | Override default API key |

### recharge_update_plan

Update an existing plan.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| plan_id | string | Yes | The plan ID |
| title | string | No | Plan title |
| description | string | No | Plan description |
| api_key | string | No | Override default API key |

### recharge_delete_plan

Delete a plan.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| plan_id | string | Yes | The plan ID |
| api_key | string | No | Override default API key |

### recharge_get_subscription_plans

Retrieve subscription plans.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| page | number | No | Page number |
| api_key | string | No | Override default API key |

### recharge_get_subscription_plan

Retrieve a specific subscription plan by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_plan_id | string | Yes | The subscription plan ID |
| api_key | string | No | Override default API key |

### recharge_create_subscription_plan

Create a new subscription plan.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| title | string | Yes | Plan title |
| description | string | No | Plan description |
| api_key | string | No | Override default API key |

### recharge_update_subscription_plan

Update an existing subscription plan.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_plan_id | string | Yes | The subscription plan ID |
| title | string | No | Plan title |
| description | string | No | Plan description |
| api_key | string | No | Override default API key |

### recharge_delete_subscription_plan

Delete a subscription plan.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_plan_id | string | Yes | The subscription plan ID |
| api_key | string | No | Override default API key |

---

## Customer Portal

### recharge_get_customer_portal_session

Get customer portal session information.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| customer_id | string | Yes | The customer ID |
| api_key | string | No | Override default API key |

### recharge_create_customer_portal_session

Create a customer portal session.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| customer_id | string | Yes | The customer ID |
| return_url | string | No | URL to return to after session |
| api_key | string | No | Override default API key |

---

## Products

### recharge_get_products

Retrieve a list of products.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| page | number | No | Page number |
| title | string | No | Filter by product title |
| api_key | string | No | Override default API key |

### recharge_get_product

Retrieve a specific product by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| product_id | string | Yes | The product ID |
| api_key | string | No | Override default API key |

---

## Shipping Rates

### recharge_get_shipping_rates

Retrieve shipping rates.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| page | number | No | Page number |
| api_key | string | No | Override default API key |

### recharge_get_shipping_rate

Retrieve a specific shipping rate by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| shipping_rate_id | string | Yes | The shipping rate ID |
| api_key | string | No | Override default API key |

### recharge_create_shipping_rate

Create a new shipping rate.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| name | string | Yes | Shipping rate name |
| price | string | Yes | Shipping price |
| api_key | string | No | Override default API key |

### recharge_update_shipping_rate

Update an existing shipping rate.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| shipping_rate_id | string | Yes | The shipping rate ID |
| name | string | No | Shipping rate name |
| price | string | No | Shipping price |
| api_key | string | No | Override default API key |

### recharge_delete_shipping_rate

Delete a shipping rate.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| shipping_rate_id | string | Yes | The shipping rate ID |
| api_key | string | No | Override default API key |

---

## Shop Management

### recharge_get_shop

Retrieve shop information.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| api_key | string | No | Override default API key |

### recharge_update_shop

Update shop configuration.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| name | string | No | Shop name |
| email | string | No | Shop email |
| timezone | string | No | Shop timezone |
| currency | string | No | Shop currency |
| domain | string | No | Shop domain |
| api_key | string | No | Override default API key |

---

## Subscriptions

### recharge_get_subscriptions

Retrieve a list of subscriptions.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| page | number | No | Page number |
| customer_id | string | No | Filter by customer ID |
| status | string | No | Filter by status: `active`, `cancelled`, `expired` |
| created_at_min | string | No | Minimum creation date (ISO 8601) |
| created_at_max | string | No | Maximum creation date (ISO 8601) |
| api_key | string | No | Override default API key |

### recharge_get_subscription

Retrieve a specific subscription by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| api_key | string | No | Override default API key |

### recharge_create_subscription

Create a new subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address_id | string | Yes | The address ID |
| next_charge_scheduled_at | string | Yes | Next charge date (ISO 8601) |
| order_interval_frequency | string | Yes | Frequency number |
| order_interval_unit | string | Yes | Unit: `day`, `week`, `month` |
| quantity | number | Yes | Quantity |
| shopify_variant_id | string | Yes | Shopify variant ID |
| api_key | string | No | Override default API key |

### recharge_update_subscription

Update an existing subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| quantity | number | No | Quantity |
| order_interval_frequency | string | No | Frequency number |
| order_interval_unit | string | No | Unit: `day`, `week`, `month` |
| next_charge_scheduled_at | string | No | Next charge date (ISO 8601) |
| api_key | string | No | Override default API key |

### recharge_cancel_subscription

Cancel a subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| cancellation_reason | string | No | Reason for cancellation |
| api_key | string | No | Override default API key |

### recharge_activate_subscription

Activate a cancelled subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| api_key | string | No | Override default API key |

### recharge_pause_subscription

Pause a subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| pause_reason | string | No | Reason for pausing |
| resume_date | string | No | Date to auto-resume (ISO 8601) |
| api_key | string | No | Override default API key |

### recharge_resume_subscription

Resume a paused subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| api_key | string | No | Override default API key |

### recharge_skip_subscription_charge

Skip the next charge for a subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| charge_date | string | Yes | Charge date to skip (ISO 8601) |
| api_key | string | No | Override default API key |

### recharge_unskip_subscription_charge

Unskip a previously skipped subscription charge.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| charge_date | string | Yes | Charge date to unskip (ISO 8601) |
| api_key | string | No | Override default API key |

### recharge_swap_subscription

Swap a subscription to a different product variant.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| shopify_variant_id | string | Yes | New Shopify variant ID |
| api_key | string | No | Override default API key |

### recharge_set_next_charge_date

Set the next charge date for a subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| date | string | Yes | New charge date (ISO 8601) |
| api_key | string | No | Override default API key |

### recharge_get_subscription_charges

Retrieve charges for a specific subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| limit | number | No | Results per page (1-250) |
| status | string | No | Filter by charge status |
| api_key | string | No | Override default API key |

### recharge_create_subscription_charge

Create a new charge for a subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| scheduled_at | string | No | Scheduled date (ISO 8601) |
| api_key | string | No | Override default API key |

### recharge_get_subscription_line_items

Retrieve line items for a specific subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| limit | number | No | Results per page (1-250) |
| api_key | string | No | Override default API key |

### recharge_create_subscription_line_item

Add a line item to a subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| shopify_variant_id | string | Yes | Shopify variant ID |
| quantity | number | Yes | Quantity |
| api_key | string | No | Override default API key |

### recharge_update_subscription_line_item

Update a subscription line item.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| line_item_id | string | Yes | The line item ID |
| quantity | number | No | New quantity |
| api_key | string | No | Override default API key |

### recharge_delete_subscription_line_item

Remove a line item from a subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| line_item_id | string | Yes | The line item ID |
| api_key | string | No | Override default API key |

### recharge_get_subscription_notes

Retrieve notes for a specific subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| limit | number | No | Results per page (1-250) |
| api_key | string | No | Override default API key |

### recharge_create_subscription_note

Add a note to a subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| body | string | Yes | Note content |
| api_key | string | No | Override default API key |

### recharge_update_subscription_note

Update a subscription note.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| note_id | string | Yes | The note ID |
| body | string | No | Updated note content |
| api_key | string | No | Override default API key |

### recharge_delete_subscription_note

Delete a subscription note.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| note_id | string | Yes | The note ID |
| api_key | string | No | Override default API key |

### recharge_get_subscription_delivery_schedule

Get delivery schedule for a subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| api_key | string | No | Override default API key |

### recharge_update_subscription_delivery_schedule

Update delivery schedule for a subscription.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| delivery_schedule | object | Yes | New delivery schedule |
| api_key | string | No | Override default API key |

---

## Tax Lines

### recharge_get_tax_lines

Retrieve tax lines.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| page | number | No | Page number |
| api_key | string | No | Override default API key |

### recharge_get_tax_line

Retrieve a specific tax line by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| tax_line_id | string | Yes | The tax line ID |
| api_key | string | No | Override default API key |

---

## Webhooks

### recharge_get_webhooks

Retrieve webhooks.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| api_key | string | No | Override default API key |

### recharge_get_webhook

Retrieve a specific webhook by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| webhook_id | string | Yes | The webhook ID |
| api_key | string | No | Override default API key |

### recharge_create_webhook

Create a new webhook.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address | string | Yes | Webhook endpoint URL |
| topic | string | Yes | Event topic to subscribe to |
| api_key | string | No | Override default API key |

### recharge_update_webhook

Update an existing webhook.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| webhook_id | string | Yes | The webhook ID |
| address | string | No | Webhook endpoint URL |
| topic | string | No | Event topic |
| api_key | string | No | Override default API key |

### recharge_delete_webhook

Delete a webhook.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| webhook_id | string | Yes | The webhook ID |
| api_key | string | No | Override default API key |

---

## Advanced Tools

### One-Time Products

#### recharge_get_onetimes

Retrieve one-time products.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| address_id | string | No | Filter by address ID |
| api_key | string | No | Override default API key |

#### recharge_get_onetime

Retrieve a specific one-time product by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| onetime_id | string | Yes | The one-time product ID |
| api_key | string | No | Override default API key |

#### recharge_create_onetime

Create a new one-time product.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| address_id | string | Yes | The address ID |
| next_charge_scheduled_at | string | Yes | Charge date (ISO 8601) |
| product_title | string | Yes | Product title |
| price | string | Yes | Product price |
| quantity | number | Yes | Quantity |
| shopify_variant_id | string | Yes | Shopify variant ID |
| variant_title | string | No | Variant title |
| api_key | string | No | Override default API key |

#### recharge_update_onetime

Update an existing one-time product.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| onetime_id | string | Yes | The one-time product ID |
| next_charge_scheduled_at | string | No | Charge date (ISO 8601) |
| product_title | string | No | Product title |
| variant_title | string | No | Variant title |
| price | string | No | Product price |
| quantity | number | No | Quantity |
| api_key | string | No | Override default API key |

#### recharge_delete_onetime

Delete a one-time product.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| onetime_id | string | Yes | The one-time product ID |
| api_key | string | No | Override default API key |

### Store Credits

#### recharge_get_store_credits

Retrieve store credits.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| customer_id | string | No | Filter by customer ID |
| api_key | string | No | Override default API key |

#### recharge_get_store_credit

Retrieve a specific store credit by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| store_credit_id | string | Yes | The store credit ID |
| api_key | string | No | Override default API key |

#### recharge_create_store_credit

Create a new store credit.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| amount | string | Yes | Credit amount |
| customer_id | string | Yes | The customer ID |
| note | string | No | Note about the credit |
| api_key | string | No | Override default API key |

#### recharge_update_store_credit

Update an existing store credit.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| store_credit_id | string | Yes | The store credit ID |
| amount | string | No | Credit amount |
| note | string | No | Note about the credit |
| api_key | string | No | Override default API key |

### Bundle Selections

#### recharge_get_bundle_selections

Retrieve bundle selections.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| subscription_id | string | No | Filter by subscription ID |
| api_key | string | No | Override default API key |

#### recharge_get_bundle_selection

Retrieve a specific bundle selection by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| bundle_selection_id | string | Yes | The bundle selection ID |
| api_key | string | No | Override default API key |

#### recharge_create_bundle_selection

Create a new bundle selection.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| subscription_id | string | Yes | The subscription ID |
| external_product_id | string | Yes | External product ID |
| external_variant_id | string | Yes | External variant ID |
| quantity | number | Yes | Quantity |
| api_key | string | No | Override default API key |

#### recharge_update_bundle_selection

Update an existing bundle selection.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| bundle_selection_id | string | Yes | The bundle selection ID |
| quantity | number | No | Quantity |
| api_key | string | No | Override default API key |

#### recharge_delete_bundle_selection

Delete a bundle selection.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| bundle_selection_id | string | Yes | The bundle selection ID |
| api_key | string | No | Override default API key |

### Retention Strategies

#### recharge_get_retention_strategies

Retrieve retention strategies.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| api_key | string | No | Override default API key |

#### recharge_get_retention_strategy

Retrieve a specific retention strategy by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| retention_strategy_id | string | Yes | The retention strategy ID |
| api_key | string | No | Override default API key |

### Async Batches

#### recharge_get_async_batches

Retrieve async batches.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| api_key | string | No | Override default API key |

#### recharge_get_async_batch

Retrieve a specific async batch by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| async_batch_id | string | Yes | The async batch ID |
| api_key | string | No | Override default API key |

#### recharge_create_async_batch

Create a new async batch.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| batch_type | string | Yes | Type of batch operation |
| requests | array | Yes | Array of batch requests |
| api_key | string | No | Override default API key |

### Notifications

#### recharge_get_notifications

Retrieve notifications.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| limit | number | No | Results per page (1-250) |
| customer_id | string | No | Filter by customer ID |
| api_key | string | No | Override default API key |

#### recharge_get_notification

Retrieve a specific notification by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| notification_id | string | Yes | The notification ID |
| api_key | string | No | Override default API key |
