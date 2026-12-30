# YallaFelSekka

**YFS Developer guide for API integration**

## Table of Contents

- [Base URL](#base-url)
- [Service Types](#service-types)
- [Grocery Order Statuses](#grocery-order-statuses)
- [E-Commerce Order Statuses](#e-commerce-order-statuses)
- [Cancel Reasons](#cancel-reasons)
- [List Cities and Districts](#list-cities-and-districts-orderslocations)
- [Order size and dimensions](#order-size-and-dimensions)
- [Add New Order](#add-new-order-ordersaddorder)
- [Add Multiple Orders](#add-multiple-orders-ordersaddmultipleorders)
- [V2-Add Multiple Orders](#v2-add-multiple-orders-ordersv2addmultipleorders)
- [Update Order](#update-order-ordersupdateorder)
- [Cancel Order](#cancel-order-orderscancelorder)
- [Get Order Details](#get-order-details-ordersorderdetails)
- [Get Order Details By ID's](#get-order-details-by-ids-ordersorderdetails_by_ids)
- [Get Orders History](#get-orders-history-ordersorders_history_by_ids)
- [List All Orders](#list-all-orders-orderslist)

---

## Base URLs

All API endpoints referenced in this documentation use one of the following base URLs depending on the environment:

### Production

`https://app.yfsdelivery.com/api/`

### Staging

`https://stg.be.platform.yfsdelivery.com/integration-service/api/`

> **Note:** Use the **Staging** URL for development, integration testing, and UAT. Use the **Production** URL only for live production transactions.


## Service Types

| Type | Value | Description |
|------|-------|-------------|
| Delivery | `1` | Standard Delivery. |
| Exchange | `2` | Return + Replacement. |
| CRP (Customer Return Pickup) | `3` | Return only. |

###### Note:
If `service_type` is not provided, the default is **1 (Delivery)**.

### 🚚 Delivery
For `Delivery`, the client must create a delivery order using using `/addorder` or `addmultipleorders` API.

### 🔄 Exchange
For `Exchange`, the client must create a delivery order using using `/addorder` or `addmultipleorders` API.

### ↩️ CRP
For `CRP`, the client must create a pickup and delivery order using using `addmultipleorders` API.

For CRP, `fragile` and `allow_to_open` each apply to both the pickup and delivery. Supply a flag on either leg or use the same value on both legs.

The pickup and delivery share the same [order size and dimensions](#order-size-and-dimensions).

#### CRP Example
```js
{
  "api_token": "256b83476ba7aa2ca0665015abc6bac286a4944d93b04c4f",
  "data": [
    {
      "service_type": 3,
      "orderid": "SYS0001",
      "order_date": "2020-11-15 14:00:00",
      "order_type": 0,  // Pickup Order
      "transport_type": 2,
      "barcode": "OR3FEZST",
      "eng_name": "Ahmed Hassan",
      "ar_name": "أحمد حسن",
      "mobile": "+201001434441",
      "phone": "0222551986",
      "email": "email@yfs.com",
      "latitude": "30.0203254",
      "longitude": "31.492839",
      "total_amount": 0,
      "shipment_amount": 100,
      "currency_code": "EGP",
      "require_refrigerator": 0,
      "number_of_parcels": 5,
      "building_no": "57",
      "street_address": "250, Degla",
      "district": "Degla",
      "landmark": "Behind Grand mall",
      "area": "Maadi",
      "notes": "Next to Alwaffa bank",
      "shop_key": "PX-172"
    },
    {
      "service_type": 3,
      "orderid": "SYS0001",
      "order_date": "2020-11-15 18:00:00",
      "order_type": 1, // Delivery Order
      "transport_type": 2,
      "barcode": "OR3TYIST",
      "eng_name": "Mohamed Ahmed",
      "ar_name": "محمد احمد",
      "mobile": "+201221434001",
      "phone": "0222551986",
      "email": "email@test.com",
      "latitude": "30.0203254",
      "longitude": "31.492839",
      "total_amount": 265.5,
      "shipment_amount": 300,
      "currency_code": "EGP",
      "require_refrigerator": 0,
      "number_of_parcels": 5,
      "building_no": "8",
      "street_address": "170, New Cairo",
      "district": "New Cairo",
      "landmark": "Mountain View Roundabout",
      "area": "New Cairo",
      "notes": "Near El Teseaan Street",
      "shop_key": "ZY-187"
    }
  ]
}
```

## Grocery Order Statuses

| Status | Value | Description |
|--------|-------|-------------|
| Assigned | `0` | The task has been assigned to a agent. |
| Started | `1` | The task has been started and the agent is on the way. |
| Successful | `2` | The task has been completed successfully. |
| Failed | `3` | The task has been completed unsuccessfully. |
| InProgress/Arrived | `4` | The task is being performed and the agent has reached the destination. |
| Unassigned | `6` | The task has not been assigned to any agent. |
| Accepted/Acknowledged | `7` | The task has been accepted by the agent which is assigned to him. |
| Decline | `8` | The task has been declined by the agent which is assigned to him. |
| Cancel | `9` | The task has been cancelled. |

## E-Commerce Order Statuses

| Status | Description |
|--------|-------------|
| **Task on Hold** | Order/task is put on hold. |
| **Unassigned** | Delivery task is not assigned to any agent |
| **Pickup Unassigned** | Pickup task is not assigned to any agent. |
| **Pickup Started** | Pickup task has started. |
| **Pickup Inprogress** | Pickup is ongoing. |
| **Pickup Assigned** | Pickup task assigned to an agent. |
| **Pickup Collected** | Items collected from merchant. |
| **Received at Hub** | Order received at a hub warehouse. |
| **Received at Main Hub** | Order received at the main warehouse. |
| **Manifest Created** | Warehouse-to-warehouse manifest created. |
| **In Transit to WH** | Order in transit between warehouses. |
| **Backward Manifest Created** | Reverse transfer manifest created. |
| **Returning to Hub** | Order is returning to hub warehouse. |
| **Returning to Main WH** | Order is returning to main warehouse. |
| **Return Received in Hub** | Reverse transfer received at hub. |
| **Return Received in Main WH** | Reverse transfer received at main warehouse. |
| **Returning to Merchant** | Return-to-merchant initiated. |
| **In Transit to Merchant** | Order on the way back to merchant. |
| **Out for Delivery** | Order assigned and agent is heading for delivery. |
| **Exchange Assigned** | Exchange request assigned to an agent. |
| **Delivery Attempt in Progress** | Delivery attempt started but not completed. |
| **Delivered Successfully** | Order delivered. |
| **Exchange Successful** | Exchange order completed successfully. |
| **Delivery Attempt Failed** | Agent attempted but failed to deliver. |
| **Pickup Cancelled** | Pickup was cancelled. |
| **Manifest Cancelled** | Warehouse transfer manifest cancelled. |
| **Cancelled** | Order cancelled due to general reasons. |
| **Returned to vendor** | Cancelled with RTV reason. |

## Cancel Reasons

| Code | Description |
|------|-------------|
| CC034 | Order is ready to be returned to the vendor |
| CC06 | Client asked to reschedule the package |
| CC016 | Customer wants to receive all of his/her orders |
| CC04 | Client phone is closed |
| CC02 | Client wrong number |
| CC09 | DA had an accident or a break down |
| CC032 | Customer rejected the order after opening it |
| CC10 | Out of zone |
| CC05 | Client rejected the package |
| CC031 | Order not received |
| CC027 | Reverse Collected |
| CC018 | Agent Fraud order stolen package / order lost |
| CC01 | Client not answering the phone |
| CC013 | Customer asked to change the location of receiving the package to another address |
| CC020 | Lost / damaged |
| CC026 | Updated Successful by Mistake |
| CC014 | Out of the courier zone |
| CC11 | Vendor asked to return the order |
| CC033 | Order reattempt |
| CC07 | Third attempt in 5 working days |
| CC03 | Client wrong address |
| CC017 | Customer wants to receive his/her order in Hub |
| CC019 | Order lost from Operations |
| CC030 | DA has denied the order |
| F003 | DA reached the customer and then customer rejected the package |
| CC08 | Package returned to vendor |
| CC012 | DA reached the customer and no one was there to receive the package |
| CC015 | Customer phone is out of service |
| CC40 | Missing Documents |

---

## List Cities and Districts [/orders/locations]

### /orders/locations [POST]

Retrieve the cities and districts that YFS accepts when you create an order with a `city`. This endpoint is available on [Production](#production) at `https://app.yfsdelivery.com/api/orders/locations`.

| Field Name | Value | Required | Description |
|------------|-------|----------|-------------|
| api_token | `Hashed Key From YFS` | Required | API access token provided by YFS. |

**Request (application/json)**

```json
{
  "api_token": "YOUR_API_TOKEN"
}
```

**Response 200 (application/json)**

This example shows the English and Arabic entries for Cairo with a subset of its districts.

```json
{
  "status": "success",
  "data": [
    {
      "city_id": "FceDyHXwpSYYF9zGW",
      "city": "Cairo",
      "districts": ["15 May", "Abdeen", "Agouza", "ElMaadi", "Nasr City", "New Cairo"]
    },
    {
      "city_id": "FceDyHXwpSYYF9zGW",
      "city": "القاهره",
      "districts": ["١٥ مايو", "المعادي", "مدينه نصر"]
    }
  ]
}
```

| Field Name | Value | Description |
|------------|-------|-------------|
| `status` | String | `success` |
| `data` | Array | Two entries per city, one in English and one in Arabic. |
| `data[].city_id` | String | Stable city identifier shared by both language entries and retained if the city name is corrected. |
| `data[].city` | String | City name to use in an order request. |
| `data[].districts` | Array of strings | District names for this entry. Use a district from the same entry as the city name. |

Cache the list and refresh it periodically, for example once a day. Keep `city_id` in your local mapping so you can refresh a city name if YFS corrects it. Send the city name in the order request.

### City and district validation

The optional `city` field is available on [Add New Order](#add-new-order-ordersaddorder), [Add Multiple Orders](#add-multiple-orders-ordersaddmultipleorders), and [V2-Add Multiple Orders](#v2-add-multiple-orders-ordersv2addmultipleorders). Send it beside `district` in each applicable order object.

- When you send a nonblank `city`, `district` is required. Choose both values from the same entry returned by `/orders/locations`. YFS ignores letter case and extra spaces when matching and saves the names using YFS spelling. Use the spelling from the lookup, including for Arabic names.
- When `city` is omitted, blank, or `null`, `district` is optional and accepts free text.
- YFS validates each order separately. A batch can include orders with and without `city`. For a CRP, each pickup and delivery object can have its own city and district.

### Location and order validation errors

| HTTP Status | Response | Cause |
|-------------|----------|-------|
| `400` | `{"status": "fail", "msg": "Unknown city \"Kairo\". Use /api/orders/locations for the allowed cities and districts."}` | The city is unknown. |
| `400` | `{"status": "fail", "msg": "Unknown district \"Nasr City\" for city \"Giza\". Use /api/orders/locations for the allowed cities and districts."}` | The district is missing or does not belong to the supplied city. |
| `401` | `{"code": 401, "message": "Unauthorized."}` | The API token is missing or invalid. |

A city or district validation error rejects the entire request, so zero orders are created even when only one order in a batch fails validation. Correct the city or district and retry with the same `orderid` for each order.

---

## Order size and dimensions

When creating an order, send **one** of the following fields or omit both if the package size is unknown. Leave the unused field out of the request.

| When to use it | Request fields (JSON excerpts) |
|---|---|
| Use a size configured for your YFS account | `{"order_size": "medium"}` |
| Provide exact measurements in centimeters | `{"dimensions": {"length_cm": 40, "width_cm": 30, "height_cm": 20}}` |
| Provide the same measurements as a string | `{"dimensions": "40*30*20"}` |

For **`order_size`**, choose `small`, `medium`, or `large`. YFS uses the measurements configured for that size on the account handling the order. If the account has no measurements for your chosen size, send `dimensions` instead.

For **`dimensions`**, provide all three measurements in centimeters. Each value must be greater than `0` and at most `9999`. Decimals are allowed. In a string, give the values in **length × width × height** order and separate them with `*`, `x`, `X`, or `×`. For example, `"40.5 x 30 x 20"` is valid. Omit unit labels such as `cm` from the value.

### Where to put the fields

| Endpoint | Location in the request |
|---|---|
| [Add New Order](#add-new-order-ordersaddorder) | In the request body, alongside `number_of_parcels`. |
| [Add Multiple Orders](#add-multiple-orders-ordersaddmultipleorders) | In each applicable object in `data[]`. Each order can use a different format. |
| [V2-Add Multiple Orders](#v2-add-multiple-orders-ordersv2addmultipleorders) | In `orders[].data` for Delivery or Exchange. For CRP, use the order objects in `orders[].data[]`. |
| [Update Order](#update-order-ordersupdateorder) | In the request body, alongside `id`. To keep existing measurements, resend the size or dimensions. |

For a CRP, the pickup and delivery share the same measurements. Specify the size or dimensions on one leg, or repeat the same field and value on both legs.

### Package validation errors

| HTTP status | Example `msg` | How to correct the request |
|---|---|---|
| `400` | `order_size must be small, medium, or large.` | Use a supported size or provide exact measurements. |
| `400` | `Dimensions are not configured for order size medium on this account.` | Check the account selected by `shop_key` or send `dimensions`. |
| `400` | `dimensions must use X*Y*Z in cm, with each value no greater than 9999.` | Check all three values and the field names or separators. |

---

## Add New Order [/orders/addorder]

### /orders/addorder [POST]

<b>Note:</b> `/addorder` API is only for `delivery` and `exchange` orders.

| Field Name | Value | Required | Description |
|------------|-------|----------|-------------|
| api_token | `Hashed Key From YFS` | Required | Access token authorized to access the API library. Provided from YFS. |
| service_type | `Integer` | Optional | 1 (Default) |
| orderid | `String` | Optional | Order ID generated from the requesting system to YFS to keep track of orders created on YFS and their matching orders on the client system |
| order_date | `DateTime` | Required | Date & Time of the order to be Delivered / Pickedup |
| order_type | `Integer` | Required | Order type: Pickup = 0, Delivery = 1 |
| transport_type | `Integer` | Optional | Transport type required for the order: 1 = Car, 2 = Bike (Default), 6 = Truck, 8 = Van |
| barcode | `Text` | Optional | Barcode for the order |
| eng_name | `Text` | Required | Customer English full name |
| ar_name | `Text` | Optional | Customer Arabic full name |
| mobile | `Text` | Required | Customer Mobile number |
| phone | `Text` | Optional | Customer Phone number |
| email | `Text (Email Format)` | Optional |  Customer Email address |
| latitude | `Text` | Optional | Customer location coordinates (Latitude) |
| longitude | `Text` | Optional | Customer location coordinates (Longitude) |
| total_amount | `Double (10,2)` | Required | Amount to be collected from the customer. |
| shipment_amount | `Double (10,2)` | Optional | Value of shipment. |
| currency_code | `String` | Optional | Currency of amount to be collected. Default (EGP) |
| require_refrigerator | `Boolean` | Optional | If the package requires special cooling conditions, Default 0 |
| number_of_parcels | `Integer` | Optional | 1 (Default) |
| order_size | `String` | Optional | Account size preset. Use `small`, `medium`, or `large`. Omit `dimensions` when using a preset. |
| dimensions | `Object` or `String` | Optional | Length, width, and height in cm. Use this instead of `order_size`. See [formats and limits](#order-size-and-dimensions). |
| fragile | `Boolean` | Optional | Marks the shipment as requiring fragile handling. |
| allow_to_open | `Boolean` | Optional | Allows the recipient to open the package at delivery. |
| building_no | `Text` | Optional | Building number for the customer |
| street_address | `Text` | Required | Street address of the customer |
| city | `Text` | Optional | Customer city name from [`/orders/locations`](#list-cities-and-districts-orderslocations). |
| district | `Text` | Required with a nonblank `city` | Use a district from the city's location entry. When `city` is omitted, blank, or `null`, `district` is optional and accepts free text. |
| landmark | `Text` | Optional | Any landmark near the customer address to help the agent reach the address easily. |
| area | `Text` | Optional | Area of the customer address |
| notes | `Text` | Optional | Special notes and remarks for the order |
| description | `Text` | Optional | Detailed description of the order |
| agent_id | `Integer` | Optional | Agent (Captain) ID to assign the task to directly |
| agent_mobile | `Text` | Optional | Agent (Captain) Mobile Number, If no Agent Id sent then will use the phone number to search for the agent and assign the task to them |
| shop_key | `Text` | Optional | Unique Shop Identifier from the customer side. If an account has more than one shop sending orders, then this key will be used to identify which shop created that order |
| instant_delivery | `Boolean` | Optional | If the shipment requires instant delivery, Default false |

**Request (application/json)**

```js
{
    "api_token": "256b83476ba7aa2ca0665015abc6bac286a4944d93b04c4f7967d91c953560a6",
    "service_type": 1,
    "orderid":"SYS0001",
    "order_date":"2020-11-15 14:00:00",
    "order_type": 1,
    "transport_type": 2,
    "barcode": "OR3FEZST",
    "eng_name":"Ahmed Hassan",
    "ar_name":"أحمد حسن",
    "mobile":"+201001434441",
    "phone":"0222551986",
    "email":"email@yfs.com",
    "latitude":"30.0203254",
    "longitude":"31.492839",
    "total_amount": 265.5,
    "shipment_amount": 300,
    "currency_code":"EGP",
    "require_refrigerator": 0,
    "number_of_parcels": 5,
    "order_size": "medium",
    "fragile": true,
    "allow_to_open": false,
    "building_no":"57",
    "street_address":"250, Degla",
    "city": "Cairo",
    "district": "ElMaadi",
    "landmark":"Behind Grand mall",
    "area":"Maadi",
    "notes":"Next to Alwaffa bank",
    "shop_key":"PX-172",
    "instant_delivery": false
}
```

**Response 200 (application/json)**

```js
{
    "status": "success",
    "msg": "Order Created successfully",
    "id": "125407739"   //ID of the newly created order, this ID will be used for any Update/Cancel/Delete operations for the order
}
```

---

## Add Multiple Orders [/orders/addmultipleorders]

This API is used to create multiple pickup and delivery tasks at once.

Place `order_size` or `dimensions` alongside `city`, `fragile`, and `allow_to_open` in each applicable order in `data[]`.

### /orders/addmultipleorders [POST]

| Field Name | Value | Required | Description |
|------------|-------|----------|-------------|
| api_token | `Hashed Key From YFS` | Required | Access token authorized to access the API library. Provided from YFS. |
| service_type | `Integer` | Optional | 1 (Default) |
| orderid | `String` | Optional | Order ID generated from the requesting system to YFS to keep track of orders created on YFS and their matching orders on the client system |
| order_date | `DateTime` | Required | Date & Time of the order to be Delivered / Pickedup |
| order_type | `Integer` | Required | Order type: Pickup = 0, Delivery = 1 |
| transport_type | `Integer` | Optional | Transport type required for the order: 1 = Car, 2 = Bike (Default), 6 = Truck, 8 = Van |
| barcode | `Text` | Optional | Barcode for the order |
| eng_name | `Text` | Required | Customer English full name |
| ar_name | `Text` | Optional | Customer Arabic full name |
| mobile | `Text` | Required | Customer Mobile number |
| phone | `Text` | Optional | Customer Phone number |
| email | `Text (Email Format)` | Optional |  Customer Email address |
| latitude | `Text` | Optional | Customer location coordinates (Latitude) |
| longitude | `Text` | Optional | Customer location coordinates (Longitude) |
| total_amount | `Double (10,2)` | Required | Amount to be collected from the customer. |
| shipment_amount | `Double (10,2)` | Optional | Value of shipment. |
| currency_code | `String` | Optional | Currency of amount to be collected. Default (EGP) |
| require_refrigerator | `Boolean` | Optional | If the package requires special cooling conditions, Default 0 |
| number_of_parcels | `Integer` | Optional | 1 (Default) |
| order_size | `String` | Optional | Account size preset. Use `small`, `medium`, or `large`. Omit `dimensions` when using a preset. |
| dimensions | `Object` or `String` | Optional | Length, width, and height in cm. Use this instead of `order_size`. See [formats and limits](#order-size-and-dimensions). |
| fragile | `Boolean` | Optional | Marks the shipment as requiring fragile handling. |
| allow_to_open | `Boolean` | Optional | Allows the recipient to open the package at delivery. |
| building_no | `Text` | Optional | Building number for the customer |
| street_address | `Text` | Required | Street address of the customer |
| city | `Text` | Optional | Customer city name from [`/orders/locations`](#list-cities-and-districts-orderslocations). |
| district | `Text` | Required with a nonblank `city` | Use a district from the city's location entry. When `city` is omitted, blank, or `null`, `district` is optional and accepts free text. |
| landmark | `Text` | Optional | Any landmark near the customer address to help the agent reach the address easily. |
| area | `Text` | Optional | Area of the customer address |
| notes | `Text` | Optional | Special notes and remarks for the order |
| description | `Text` | Optional | Detailed description of the order |
| agent_id | `Integer` | Optional | Agent (Captain) ID to assign the task to directly |
| agent_mobile | `Text` | Optional | Agent (Captain) Mobile Number, If no Agent Id sent then will use the phone number to search for the agent and assign the task to them |
| shop_key | `Text` | Optional | Unique Shop Identifier from the customer side. If an account has more than one shop sending orders, then this key will be used to identify which shop created that order |
| instant_delivery | `Boolean` | Optional | If the shipment requires instant delivery, Default false |

**Request (application/json)**

```js
{
    "api_token": "256b83476ba7aa2ca0665015abc6bac286a4944d93b04c4f7967d91c953560a6",
    "data": [
                {
                    "service_type": 1,
                    "orderid":"SYS0001",
                    "order_date":"2020-11-15 14:00:00",
                    "order_type": 1,
                    "transport_type": 2,
                    "barcode": "OR3FEZST1",
                    "eng_name":"Ahmed Hassan",
                    "ar_name":"أحمد حسن",
                    "mobile":"+201001434441",
                    "phone":"0222551986",
                    "email":"email@yfs.com",
                    "latitude":"30.0203254",
                    "longitude":"31.492839",
                    "total_amount": 0,
                    "shipment_amount": 100,
                    "currency_code":"EGP",
                    "require_refrigerator": 0,
                    "number_of_parcels": 5,
                    "order_size": "small",
                    "building_no":"57",
                    "street_address":"250, Degla",
                    "district":"Degla",
                    "landmark":"Behind Grand mall",
                    "area":"Maadi",
                    "notes":"Next to Alwaffa bank",
                    "shop_key":"PX-172",
                    "instant_delivery": false
                },
                {
                    "service_type": 1,
                    "orderid":"SYS0002",
                    "order_date":"2020-11-15 18:00:00",
                    "order_type": 1,
                    "transport_type": 2,
                    "barcode": "OR3FEZST2",
                    "eng_name":"Mohamed Ahmed",
                    "ar_name":"محمد احمد",
                    "mobile":"+201221434001",
                    "phone":"0222551986",
                    "email":"email@test.com",
                    "latitude":"30.0203254",
                    "longitude":"31.492839",
                    "total_amount": 265.5,
                    "shipment_amount": 300,
                    "currency_code":"EGP",
                    "require_refrigerator": 0,
                    "number_of_parcels": 5,
                    "dimensions": "40*30*20",
                    "building_no":"8",
                    "street_address":"170, New Cairo",
                    "city": "Cairo",
                    "district":"New Cairo",
                    "fragile": false,
                    "allow_to_open": true,
                    "landmark":"Mountain View Roundabout",
                    "area":"New Cairo",
                    "notes":"Near El Teseaan Street",
                    "shop_key":"ZY-187",
                    "instant_delivery": false
                }
            ]
}
```

**Response 200 (application/json)**

```js
{
    "status": "success",
    "msg": "Order Created successfully.",
    "id": [
        [
            "PMKN-SYS0001",
            650967,
            2508287567828,
            "OR3FEZST1"
        ],
        [
            "PMKN-SYS0002",
            650968,
            250828581600,
            "OR3FEZST2"
        ]
    ]
}
```

---

## V2-Add Multiple Orders [/orders/v2/addmultipleorders]

This API is used to create multiple service_type orders at once.

Place `order_size` or `dimensions` alongside `city`, `fragile`, and `allow_to_open` in the order object at `orders[].data` for Delivery and Exchange, or inside the pickup and delivery objects at `orders[].data[]` for CRP.

### /orders/v2/addmultipleorders [POST]

| Field Name | Value | Required | Description |
|------------|-------|----------|-------------|
| api_token | `Hashed Key From YFS` | Required | Access token authorized to access the API library. Provided from YFS. |
| service_type | `Integer` | Optional | 1 (Default) |
| orderid | `String` | Optional | Order ID generated from the requesting system to YFS to keep track of orders created on YFS and their matching orders on the client system |
| order_date | `DateTime` | Required | Date & Time of the order to be Delivered / Pickedup |
| order_type | `Integer` | Required | Order type: Pickup = 0, Delivery = 1 |
| transport_type | `Integer` | Optional | Transport type required for the order: 1 = Car, 2 = Bike (Default), 6 = Truck, 8 = Van |
| barcode | `Text` | Optional | Barcode for the order |
| eng_name | `Text` | Required | Customer English full name |
| ar_name | `Text` | Optional | Customer Arabic full name |
| mobile | `Text` | Required | Customer Mobile number |
| phone | `Text` | Optional | Customer Phone number |
| email | `Text (Email Format)` | Optional |  Customer Email address |
| latitude | `Text` | Optional | Customer location coordinates (Latitude) |
| longitude | `Text` | Optional | Customer location coordinates (Longitude) |
| total_amount | `Double (10,2)` | Required | Amount to be collected from the customer. |
| shipment_amount | `Double (10,2)` | Optional | Value of shipment. |
| currency_code | `String` | Optional | Currency of amount to be collected. Default (EGP) |
| require_refrigerator | `Boolean` | Optional | If the package requires special cooling conditions, Default 0 |
| number_of_parcels | `Integer` | Optional | 1 (Default) |
| order_size | `String` | Optional | Account size preset. Use `small`, `medium`, or `large`. Omit `dimensions` when using a preset. |
| dimensions | `Object` or `String` | Optional | Length, width, and height in cm. Use this instead of `order_size`. See [formats and limits](#order-size-and-dimensions). |
| fragile | `Boolean` | Optional | Marks the shipment as requiring fragile handling. |
| allow_to_open | `Boolean` | Optional | Allows the recipient to open the package at delivery. |
| building_no | `Text` | Optional | Building number for the customer |
| street_address | `Text` | Required | Street address of the customer |
| city | `Text` | Optional | Customer city name from [`/orders/locations`](#list-cities-and-districts-orderslocations). |
| district | `Text` | Required with a nonblank `city` | Use a district from the city's location entry. When `city` is omitted, blank, or `null`, `district` is optional and accepts free text. |
| landmark | `Text` | Optional | Any landmark near the customer address to help the agent reach the address easily. |
| area | `Text` | Optional | Area of the customer address |
| notes | `Text` | Optional | Special notes and remarks for the order |
| description | `Text` | Optional | Detailed description of the order |
| agent_id | `Integer` | Optional | Agent (Captain) ID to assign the task to directly |
| agent_mobile | `Text` | Optional | Agent (Captain) Mobile Number, If no Agent Id sent then will use the phone number to search for the agent and assign the task to them |
| shop_key | `Text` | Optional | Unique Shop Identifier from the customer side. If an account has more than one shop sending orders, then this key will be used to identify which shop created that order |
| instant_delivery | `Boolean` | Optional | If the shipment requires instant delivery, Default false |

**Request (application/json)**

```js
{
  "api_token": "256b83476ba7aa2ca0665015abc6bac286a4944d93b04c4f7967d91c953560a6",
  "orders": [
    {
      "service_type": 1,
      "data": {
        "orderid": "SYS0011",
        "order_date": "2026-04-27 18:00:00",
        "order_type": 1,
        "transport_type": 2,
        "barcode": "OR3FEZS11",
        "eng_name": "Mohamed Ahmed",
        "ar_name": "محمد احمد",
        "mobile": "+201221434001",
        "phone": "0222551986",
        "email": "email@test.com",
        "latitude": "30.0203254",
        "longitude": "31.492839",
        "total_amount": 265.5,
        "shipment_amount": 300,
        "currency_code": "EGP",
        "require_refrigerator": 0,
        "number_of_parcels": 5,
        "dimensions": { "length_cm": 40, "width_cm": 30, "height_cm": 20 },
        "fragile": true,
        "allow_to_open": false,
        "building_no": "8",
        "street_address": "170, New Cairo",
        "city": "Cairo",
        "district": "New Cairo",
        "landmark": "Mountain View Roundabout",
        "area": "New Cairo",
        "notes": "Near El Teseaan Street",
        "shop_key": "ZY-187",
        "instant_delivery": false
      }
    },
    {
      "service_type": 2,
      "data": {
        "orderid": "SYS0021",
        "order_date": "2026-04-27 18:00:00",
        "order_type": 1,
        "transport_type": 2,
        "barcode": "OR3FEZS22",
        "eng_name": "Mohamed Ahmed",
        "ar_name": "محمد احمد",
        "mobile": "+201221434001",
        "phone": "0222551986",
        "email": "email@test.com",
        "latitude": "30.0203254",
        "longitude": "31.492839",
        "total_amount": 265.5,
        "shipment_amount": 300,
        "currency_code": "EGP",
        "require_refrigerator": 0,
        "number_of_parcels": 5,
        "order_size": "large",
        "building_no": "8",
        "street_address": "170, New Cairo",
        "district": "New Cairo",
        "landmark": "Mountain View Roundabout",
        "area": "New Cairo",
        "notes": "Near El Teseaan Street",
        "shop_key": "ZY-187",
        "instant_delivery": false
      }
    },
    {
      "service_type": 3,
      "data": [
        {
          "orderid": "SYS0033",
          "order_date": "2026-04-27 14:00:00",
          "order_type": 0,
          "transport_type": 2,
          "barcode": "OR3FEZS33",
          "eng_name": "Ahmed Hassan",
          "ar_name": "أحمد حسن",
          "mobile": "+201001434441",
          "phone": "0222551986",
          "email": "email@yfs.com",
          "latitude": "30.0203254",
          "longitude": "31.492839",
          "total_amount": 0,
          "shipment_amount": 0,
          "currency_code": "EGP",
          "require_refrigerator": 0,
          "number_of_parcels": 5,
          "dimensions": "30 x 20 x 10",
          "building_no": "57",
          "street_address": "250, Degla",
          "city": "Cairo",
          "district": "ElMaadi",
          "fragile": true,
          "allow_to_open": false,
          "landmark": "Behind Grand mall",
          "area": "Maadi",
          "notes": "Next to Alwaffa bank",
          "shop_key": "PX-172",
          "instant_delivery": false
        },
        {
          "orderid": "SYS0033",
          "order_date": "2026-04-27 18:00:00",
          "order_type": 1,
          "transport_type": 2,
          "barcode": "OR3FEZS33",
          "eng_name": "Mohamed Ahmed",
          "ar_name": "محمد احمد",
          "mobile": "+201221434001",
          "phone": "0222551986",
          "email": "email@test.com",
          "latitude": "30.0203254",
          "longitude": "31.492839",
          "total_amount": 0,
          "shipment_amount": 0,
          "currency_code": "EGP",
          "require_refrigerator": 0,
          "number_of_parcels": 5,
          "dimensions": "30 x 20 x 10",
          "building_no": "8",
          "street_address": "170, New Cairo",
          "city": "Cairo",
          "district": "New Cairo",
          "landmark": "Mountain View Roundabout",
          "area": "New Cairo",
          "notes": "Near El Teseaan Street",
          "shop_key": "ZY-187",
          "instant_delivery": false
        }
      ]
    }
  ]
}
```

**Response 200 (application/json)**

```js
{
    "status": "success",
    "msg": "Order Created successfully.",
    "orders": [
        {
            "order_id": "PMKN-SYS0011",
            "id": 662174,
            "job_id": 2604271267948,
            "barcode": "OR3FEZS11"
        },
        {
            "order_id": "PMKN-SYS0021",
            "id": 662175,
            "job_id": 2604271470393,
            "barcode": "OR3FEZS22"
        },
        {
            "order_id": "PMKN-SYS0033",
            "id": 662176,
            "job_id": 2604272482221,
            "barcode": "OR3FEZS33"
        },
        {
            "order_id": "PMKN-SYS0033",
            "id": 662177,
            "job_id": 2604278563523,
            "barcode": "OR3FEZS33"
        }
    ]
}
```

---

## Update Order [/orders/updateorder]

### /orders/updateorder [POST]

Update order details.<br/>
<b>Note:</b> Only delivery service_type orders are allowed to be updated.

The order retains the `city`, `fragile`, and `allow_to_open` values set at creation. This endpoint ignores those fields in the request.

> **To keep the package measurements**, resend either `order_size` or `dimensions`, even when changing only the address or another field. Omitting both can clear the saved measurements. Sending explicit `dimensions` replaces any previous size preset.

| Field Name | Value | Required | Description |
|------------|-------|----------|-------------|
| api_token | `Hashed Key From YFS` | Required | Access token authorized to access the API library. Provided from YFS. |
| id | `BigInt` | Required | The OrderID generated when the Order was first created. |
| orderid | `String` | Optional | Order ID generated from the requesting system to YFS to keep track of orders created on YFS and their matching orders on the client system |
| order_date | `DateTime` | Required | Date & Time of the order to be Delivered / Pickedup |
| transport_type | `Integer` | Optional | Transport type required for the order: 1 = Car, 2 = Bike (Default), 6 = Truck, 8 = Van |
| barcode | `Text` | Optional | Barcode for the order |
| eng_name | `Text` | Required | Customer English full name |
| ar_name | `Text` | Optional | Customer Arabic full name |
| mobile | `Text` | Required | Customer Mobile number |
| phone | `Text` | Optional | Customer Phone number |
| email | `Text (Email Format)` | Optional |  Customer Email address |
| latitude | `Text` | Optional | Customer location coordinates (Latitude) |
| longitude | `Text` | Optional | Customer location coordinates (Longitude) |
| total_amount | `Double (10,2)` | Required | Amount to be collected from the customer. |
| shipment_amount | `Double (10,2)` | Optional | Value of shipment. |
| currency_code | `String` | Optional | Currency of amount to be collected. Default (EGP) |
| require_refrigerator | `Boolean` | Optional | If the package requires special cooling conditions, Default 0 |
| number_of_parcels | `Integer` | Optional | 1 (Default) |
| order_size | `String` | Optional | Account size preset. Use `small`, `medium`, or `large`. Omit `dimensions` when using a preset. |
| dimensions | `Object` or `String` | Optional | Length, width, and height in cm. Use this instead of `order_size`. See [formats and limits](#order-size-and-dimensions). |
| building_no | `Text` | Optional | Building number for the customer |
| street_address | `Text` | Required | Street address of the customer |
| district | `Text` | Required | District of the customer |
| landmark | `Text` | Optional | Any landmark near the customer address to help the agent reach the address easily. |
| area | `Text` | Optional | Area of the customer address |
| notes | `Text` | Optional | Special notes and remarks for the order |
| description | `Text` | Optional | Detailed description of the order |
| agent_id | `Integer` | Optional | Agent (Captain) ID to assign the task to directly |
| agent_mobile | `Text` | Optional | Agent (Captain) Mobile Number, If no Agent Id sent then will use the phone number to search for the agent and assign the task to them |
| shop_key | `Text` | Optional | Unique Shop Identifier from the customer side. If an account has more than one shop sending orders, then this key will be used to identify which shop created that order |
| instant_delivery | `Boolean` | Optional | If the shipment requires instant delivery, Default false |

**Request (application/json)**

```js
{
    "api_token":"fe7dce957a527e9c7b91f00bd697fade91a02bf0389544568b27950240478404",
    "id":125407739,
    "orderid":"SYS0001",
    "order_date":"2020-11-15 14:00:00",
    "transport_type": 2,
    "barcode": "OR3FEZST",
    "eng_name":"Ahmed Hassan",
    "ar_name":"أحمد حسن",
    "mobile":"+201001434441",
    "phone":"0222551986",
    "email":"email@yfs.com",
    "latitude":"30.0203254",
    "longitude":"31.492839",
    "total_amount": 265.5,
    "shipment_amount": 300,
    "currency_code":"EGP",
    "require_refrigerator": 0,
    "number_of_parcels": 5,
    "dimensions": "40.5*30*20",
    "building_no":"57",
    "street_address":"250, Degla",
    "district":"Degla",
    "landmark":"Behind Grand mall",
    "area":"Maadi",
    "notes":"Next to Alwaffa bank",
    "agent_id":48253,
    "agent_mobile": "+201001585897",
    "shop_key":"ZY-187",
    "instant_delivery": true
}
```

**Response 200 (application/json, excerpt)**

```js
{
    "msg": "Order Updated successfully.",
    "data": {
        "id": 125407739,
        "orderid": "SYS0001",
        "order_date": "2020-11-15 14:00:00",
        "order_type": "Delivery",
        "eng_name": "Ahmed Hassan",
        "ar_name": "أحمد حسن",
        "mobile": "+201001434441",
        "phone": "0222551986",
        "email": "email@yfs.com",
        "latitude": "30.0203254",
        "longitude": "31.492839",
        "total_amount": 265.5,
        "currency_code": "EGP",
        "require_refrigerator": 0,
        "number_of_parcels": 5,
        "order_size": null,
        "dimensions": {
            "length_cm": 40.5,
            "width_cm": 30,
            "height_cm": 20
        },
        "building_no": "57",
        "street_address": "250, Degla",
        "district": "Degla",
        "landmark": "Behind Grand mall",
        "area": "Maadi",
        "notes": "Next to Alwaffa bank"
    }
}
```

---

## Cancel Order [/orders/cancelorder]

### /orders/cancelorder [POST]

Cancel an order using its job_id.

**Request (application/json)**

```js
{
    "api_token":"fe7dce957a527e9c7b91f00bd697fade91a02bf0389544568b27950240478404",
    "id":125407739
}
```

**Response 201 (application/json)**

```js
{
    "status": "success",
    "msg": "Order successfully cancelled"
}
```

---

## Get Order Details [/orders/orderdetails]

### /orders/orderdetails [POST]

Retrive the order details using the Order ID.

Order details from `/orders/orderdetails`, `/orders/orderdetails_by_ids`, and `/orders/list` return `fragile` and `allow_to_open` as `true`, `false`, or `null`.

These endpoints also return [order size and dimensions](#order-size-and-dimensions).

- `order_size` is the preset name or `null`. After an update, the name can be `null` even when measurements are available.
- `dimensions` is an object with `length_cm`, `width_cm`, and `height_cm`, even if you sent a string. It is `null` when measurements are unavailable.

A response can contain both a preset and its measurements. When reusing the data in a request, send only one of the two fields.

**Request (application/json)**

```js
{
    "api_token":"fe7dce957a527e9c7b91f00bd697fade91a02bf0389544568b27950240478404",
    "id":125407739
}
```

**Response 200 (application/json, excerpt)**

```js
{
    "status": "success",
    "data": {
        "id": 125407739,
        "orderid": "SYS0001",
        "order_date": "2020-11-15 14:00:00",
        "order_type": "Delivery",
        "eng_name": "Ahmed Hassan",
        "ar_name": "أحمد حسن",
        "mobile": "+201001434441",
        "phone": "0222551986",
        "email": "email@yfs.com",
        "latitude": "30.0203254",
        "longitude": "31.492839",
        "total_amount": 265.5,
        "currency_code": "EGP",
        "require_refrigerator": 0,
        "number_of_parcels": 5,
        "order_size": null,
        "dimensions": {
            "length_cm": 40.5,
            "width_cm": 30,
            "height_cm": 20
        },
        "fragile": true,
        "allow_to_open": false,
        "building_no": "57",
        "street_address": "250, Degla",
        "district": "Degla",
        "landmark": "Behind Grand mall",
        "area": "Maadi",
        "notes": "Next to Alwaffa bank",
        "tracking_link": "https://tracking.yallafelsekka.com/0cSGca166"
    }
}
```

---

## Get Order Details By ID's [/orders/orderdetails_by_ids]

### /orders/orderdetails_by_ids [POST]

Retrive the orders details using the Order ID List.

**Request (application/json)**

```js
{
    "api_token":"fe7dce957a527e9c7b91f00bd697fade91a02bf0389544568b27950240478404",
    "ids": [23454, 23455, 23456]
}
```

**Response 200 (application/json, excerpt)**

```js
{
    "status": "success",
    "data": [
        {
            "id": 23454,
            "order_size": "medium",
            "dimensions": { "length_cm": 40, "width_cm": 30, "height_cm": 20 }
        },
        {
            "id": 23455,
            "order_size": null,
            "dimensions": null
        }
    ]
}
```

---

## Get Orders History [/orders/orders_history_by_ids]

### /orders/orders_history_by_ids [POST]

Retrive the orders history using the a list of Order ID's.

**Request (application/json)**

```js
{
    "api_token":"fe7dce957a527e9c7b91f00bd697fade91a02bf0389544568b27950240478404",
    "ids": [30667, 26544]
}
```

**Response 201 (application/json)**

```js
{
    "status": "success",
    "data": [
        {
            "30667": [
                        {
                            "id": 30667,
                            "orderid": "335275739",
                            "order_date": "2021-12-18 12:48:25",
                            "history_type": "Assigned",
                            "latitude": null,
                            "longitude": null,
                            "creation_datetime": "2021-12-18 13:15:58"
                        },
                        {
                            "id": 30667,
                            "orderid": "335275739",
                            "order_date": "2021-12-18 12:48:25",
                            "history_type": "Started",
                            "latitude": "31.2285228",
                            "longitude": "29.9618979",
                            "creation_datetime": "2021-12-19 00:55:12"
                        },
                        {
                            "id": 30667,
                            "orderid": "335275739",
                            "order_date": "2021-12-18 12:48:25",
                            "history_type": "InProgress",
                            "latitude": "31.2285228",
                            "longitude": "29.9618979",
                            "creation_datetime": "2021-12-19 00:55:12"
                        },
                        {
                            "id": 30667,
                            "orderid": "335275739",
                            "order_date": "2021-12-18 12:48:25",
                            "history_type": "Successful",
                            "latitude": "31.2285228",
                            "longitude": "29.9618979",
                            "creation_datetime": "2021-12-19 00:55:12"
                        }
                    ],
            "26544": [
                        {
                            "id": 26544,
                            "orderid": "8976465498",
                            "order_date": "2021-12-18 12:48:25",
                            "history_type": "Assigned",
                            "latitude": null,
                            "longitude": null,
                            "creation_datetime": "2021-12-18 13:15:58"
                        },
                        {
                            "id": 26544,
                            "orderid": "8976465498",
                            "order_date": "2021-12-18 12:48:25",
                            "history_type": "Started",
                            "latitude": "31.2285228",
                            "longitude": "29.9618979",
                            "creation_datetime": "2021-12-19 00:55:12"
                        },
                        {
                            "id": 26544,
                            "orderid": "8976465498",
                            "order_date": "2021-12-18 12:48:25",
                            "history_type": "InProgress",
                            "latitude": "31.2285228",
                            "longitude": "29.9618979",
                            "creation_datetime": "2021-12-19 00:55:12"
                        },
                        {
                            "id": 26544,
                            "orderid": "8976465498",
                            "order_date": "2021-12-18 12:48:25",
                            "history_type": "Successful",
                            "latitude": "31.2285228",
                            "longitude": "29.9618979",
                            "creation_datetime": "2021-12-19 00:55:12"
                        }
                    ]
        }
    ]
}
```

---

## List All Orders [/orders/list]

### /orders/list [POST]

Retrive a list of all orders for a specified company using the authentication key.

**Request (application/json)**

```js
{
    "api_token":"fe7dce957a527e9c7b91f00bd697fade91a02bf0389544568b27950240478404"
}
```

**Response 200 (application/json, excerpt)**

```js
{
    "status": "success",
    "data": [
        {
            "id": 23454,
            "order_size": "medium",
            "dimensions": { "length_cm": 40, "width_cm": 30, "height_cm": 20 }
        },
        {
            "id": 23455,
            "order_size": null,
            "dimensions": null
        }
    ]
}
```
