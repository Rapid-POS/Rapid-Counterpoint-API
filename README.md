# Rapid CounterPoint API

**Updated January 4th, 2027 (v2.00.00)**

The Rapid POS CounterPoint API provides access to your NCR CounterPoint retail management system data through a REST API. This API enables integration with mobile applications, third-party systems, and custom solutions.

> **Note:** This API requires CounterPoint version 8.5.6.2 or later. For compatibility questions, contact Rapid Support.

## Overview

The Rapid CounterPoint API exposes your NCR CounterPoint data through a standard REST interface. External systems can read items, customers, documents, inventory, and purchasing data, and can create and update items, customers, documents, prices, costs, inventory adjustments, and inventory transfers. See [What the API Can and Can't Do](#what-the-api-can-and-cant-do) for the full list. All endpoints require both an API key and valid CounterPoint user credentials.

**Minimum System Requirements:**

- Minimum Counterpoint version: 8.5.6.2
- Minimum SQL Server version: 2016
- Minimum Supported Operating System version: Windows Server 2016 or Windows 11 Pro
- Minimum PowerShell version: 5.1

> [!WARNING]
> Your environment must meet our [CI/CD Connector Requirements](https://github.com/Rapid-POS/Miscellaneous-Documents/blob/main/CICD-Connector-Requirements.md) (server access, firewall rules, etc.) before any install or upgrade. Troubleshooting, manual installs, or follow-up work resulting from unmet requirements will be billed at standard T&M rates.

## Table of Contents

- [Section 1: Authentication](#section-1-authentication)
- [Section 2: Connection URLs and Environments](#section-2-connection-urls-and-environments)
- [Section 3: Pagination and Filtering](#section-3-pagination-and-filtering)
- [Section 4: Common Endpoints](#section-4-common-endpoints)
- [Section 5: Working with Orders](#section-5-working-with-orders)
- [Section 6: Error Handling](#section-6-error-handling)
- [Section 7: Error Codes](#section-7-error-codes)
- [Section 8: Examples](#section-8-examples)
- [Section 9: FAQ](#section-9-faq)

---

## Section 1: Authentication

All API access requires both an API key and valid CounterPoint user credentials.

### Required Headers

| Header | Description |
|---|---|
| `x-api-key` | Your API key (contact Rapid to obtain) |
| `Content-Type` | `application/json` |

### Getting an Access Token

**Endpoint:** `POST /Authentication/Token`

The username is your CounterPoint company alias and user ID, separated by a period. The company alias decides which CounterPoint company (database) every call made with that token uses. See [Practice vs. Live Companies](#practice-vs-live-companies).

**Request body:**

```json
{
  "username": "{CompanyAlias}.{UserId}",
  "password": "{UserPassword}"
}
```

**Example:**

```bash
curl -X POST "https://rapid.cpapi.com/Authentication/Token" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "RAPIDPOS.RAPID",
    "password": "your_password"
  }'
```

**Response:**

```json
{
  "user": {
    "USR_ID": "RAPID",
    "NAM": "Rapid User"
  },
  "expiresIn": 720,
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "base64_refresh_token"
}
```

### Using the Access Token

Include the access token in the `Authorization` header for all subsequent API calls:

```bash
curl -X GET "https://rapid.cpapi.com/Items" \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." \
  -H "x-api-key: YOUR_API_KEY"
```

### Refreshing Tokens

**Endpoint:** `POST /Authentication/TokenRefresh`

**Request body:**

```json
{
  "refreshToken": "your_refresh_token",
  "accessToken": "your_current_access_token"
}
```

### How to Obtain Your API Key

1. Contact Rapid Support
2. Provide your company information and intended use case
3. Rapid will provision an API key for your environment
4. Use the provided API key in the `x-api-key` header

[Click here to start a support ticket to obtain your API key](mailto:support@rapidpos.com)

### Permissions

The API key and the CounterPoint user's security do not limit which endpoints a connection can use. Any connection with a valid key and login can call every read and write endpoint. Control access by who you give the API key and CounterPoint login to, for example by giving a developer a login for your practice company only. If you need writes limited to specific areas (documents, prices, inventory), contact Rapid Support for a quote.

> **Note:** A wrong password returns HTTP 401 Unauthorized. Signing in as a CounterPoint user with no password also returns HTTP 401.

### Device Identification Headers

You can identify the calling device with four optional request headers. They work with both Bearer and Basic authentication.

| Header | Description |
|---|---|
| `X-Device-Id` | Device ID |
| `X-Device-Name` | Device name |
| `X-Device-Serial` | Device serial number |
| `X-Device-Imei` | Device IMEI |

- Each value is kept to printable ASCII, with a maximum of 64 characters. Missing headers are skipped.
- On database writes, the API sets two SQL Server `SESSION_CONTEXT` keys that audit triggers can read: `RAPID_USER` (the signed-in user) and `RAPID_DEVICE`. Each is limited to 128 characters. These keys require SQL Server 2016 or later.
- Audit triggers that read these keys are set up separately. Contact Rapid Support if you need them.

```http
GET /Documents?documentType=O HTTP/1.1
Authorization: Bearer <access token>
X-Device-Id: c58e8ec12eea2f0f
X-Device-Name: Device_236
X-Device-Serial: 24136524700027
X-Device-Imei: 356466670266967
```

Resulting `RAPID_DEVICE` value: `Device_236 [c58e8ec12eea2f0f] sn=24136524700027 imei=356466670266967`

---

## Section 2: Connection URLs and Environments

### Private vs. Public URL

When the API is installed, Rapid provides one of two URL types:

| URL type | Format | Use it when |
|---|---|---|
| Private | `https://[server-name]:[port]/` | The integration runs on your own network. This address only works from inside your network. |
| Public | `https://[name]-cpapi.rapidextras.com` | The integration is a cloud service or runs outside your network. |

If a cloud-based integration can't connect using a `server-name:port` address, it needs the public URL. Contact Rapid Support to have one set up.

### Practice vs. Live Companies

Your practice and live companies use the **same API URL and the same API key**. There's no practice-only key. The company is chosen when you request your token:

- Practice: `{PracticeCompanyAlias}.{UserId}`
- Live: `{LiveCompanyAlias}.{UserId}`

Every call made with that token runs against that company. There's no separate address or parameter on individual calls. To switch companies, request a new token with the other company alias.

> **Tip:** Keep a separate token or configuration for each environment so test traffic never reaches your live company by mistake.

One API install serves both companies, so an API update or fix applies to live and practice at the same time. You can test a change in your practice company as soon as it's released. Your practice company can be refreshed from live on request, or on a schedule. Contact Rapid Support to set this up.

### Multi-Site

For Multi-Site customers, the API is normally installed on the **hub server only**. The hub holds data from every store, so one install covers most integrations. Store data reaches the hub when replication runs, and anything created at the hub reaches the stores the same way.

An install at each store server may be needed if the integration needs live data from a store, needs transactions to appear at a store immediately, has apps or devices at the store that connect to the store server directly, or must keep working when the hub or the connection between sites is down. Contact Rapid Support to discuss.

---

## Section 3: Pagination and Filtering

Most list endpoints support pagination to manage large result sets efficiently.

### Pagination Parameters

| Parameter | Type | Description |
|---|---|---|
| `Page` | integer (optional) | Page number (1-based indexing). Default: 1 |
| `PageSize` | integer (optional) | Records per page. Default: 50. Maximum: 250. The maximum is a per-installation setting (`ApiSettings.MaxRows`). A request larger than the maximum is not rejected. It is reduced to the maximum, so `PageSize=500` returns 250 records. Use `Page` to read the remaining records. |
| `StartDate` | datetime (optional) | Filter from this date/time. The field filtered depends on the endpoint. See [About Date Filters](#about-date-filters). Format: ISO 8601 or YYYY-MM-DD |
| `EndDate` | datetime (optional) | Filter to this date/time. The field filtered depends on the endpoint. See [About Date Filters](#about-date-filters). Format: ISO 8601 or YYYY-MM-DD |
| `Include` | boolean (optional) | Include related data (e.g. barcodes, grid dimensions, document status). Default: false. `GET /Items` (the list) ignores it and always returns barcodes, inventory, and prices on every item |
| `Keyword` | string (optional) | Search term for filtering results using CounterPoint Data Dictionary fields |

There's no call-rate limit on the API. For large lists, such as a full item catalog, page through at the maximum page size, and use the date filter to pull only what changed since your last sync instead of the full list every time.

### About Date Filters

`StartDate` and `EndDate` filter on a different field depending on the endpoint.

| Endpoint | Field filtered |
|---|---|
| `GET /Documents` | `RS_UTC_DT`, the date and time the record was last modified, in UTC |
| `GET /Items` | `LST_MAINT_DT`, the date the item was last maintained |
| `GET /Customers` | `LST_MAINT_DT`, the date the customer was last maintained |
| `GET /DocumentHistory` | Ticket date (`TKT_DT`). Only the date is used; the time of day is ignored |
| `GET /ItemAccountCodes`, `/ItemCategories`, `/ItemMixMatchCodes`, `/ItemTaxCategories`, `/ItemUnits` | `RS_UTC_DT` |
| `GET /InventoryAdjustmentHistory` | Event date (`EVENT_DAT`) |
| `GET /TransferHistory` | Event date (`EVENT_DAT`) |
| `GET /PurchaseOrders`, `/Receivings`, `/Stores`, `/Vendors` | Not applied. The parameters are accepted and ignored, and the full list is returned |

- Pass times in UTC for the `RS_UTC_DT` endpoints.
- For incremental syncs, use the endpoint's own field from the table.
- If you get no results, try a wider range. An empty result can simply mean no record falls in that window.

### Basic Pagination

```bash
# Get first page (default 50 records)
curl -X GET "https://rapid.cpapi.com/Items" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "x-api-key: YOUR_API_KEY"

# Get second page with 25 records per page
curl -X GET "https://rapid.cpapi.com/Items?Page=2&PageSize=25" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "x-api-key: YOUR_API_KEY"
```

### Date Range Filtering

```bash
curl -X GET "https://rapid.cpapi.com/Items?StartDate=2024-01-01&EndDate=2024-01-31&Page=1&PageSize=100" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "x-api-key: YOUR_API_KEY"
```

### Search with Pagination

```bash
curl -X GET "https://rapid.cpapi.com/Items?Keyword=shirt&Page=1&PageSize=50" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "x-api-key: YOUR_API_KEY"
```

### Iterating Through All Records

```javascript
let page = 1;
const pageSize = 50;
let hasMoreData = true;

while (hasMoreData) {
  const response = await fetch(
    `https://rapid.cpapi.com/Items?Page=${page}&PageSize=${pageSize}`,
    {
      headers: {
        Authorization: "Bearer YOUR_TOKEN",
        "x-api-key": "YOUR_API_KEY",
      },
    }
  );

  const data = await response.json();

  if (data.length === 0) {
    hasMoreData = false;
  } else {
    console.log(`Processing page ${page} with ${data.length} records`);
    page++;
  }
}
```

---

## Section 4: Common Endpoints

### What the API Can and Can't Do

| Area | Read | Create / Update |
|---|---|---|
| Items | Yes | Yes, one at a time or up to 500 per call |
| Item prices | Yes | Yes, one at a time or up to 500 per call |
| Calculated (selling) price | Yes | — |
| Item costs (last cost and standard cost, per location) | Yes | Yes, one item and location per call. Average cost can't be set |
| Customers | Yes | Yes, one at a time or up to 500 per call |
| Documents (tickets, orders, holds, quotes) | Yes | Create |
| Layaways | Yes | Create. See [Creating Layaways](#creating-layaways) |
| Completed tickets (history) | Yes | No |
| Inventory quantities | Yes | Through inventory adjustments |
| Inventory adjustments | Yes (history) | Create |
| Stores and stations | Yes | No |
| Vendors | Yes | No |
| Item reference lists (units, categories, tax categories, account codes, mix-and-match codes) | Yes | No |
| Purchase requests | — | Create |
| Purchase orders | Open POs only | No |
| Receivings | Yes | No. Receivers are posted in CounterPoint |
| Inventory transfers | Yes (history) | Create (transfer out). See [Creating Transfers](#creating-transfers) |
| Converting a quote into an order or layaway | — | Not supported |
| Voiding a quote | — | Yes. Open quotes only, and it can't be undone |
| Voiding or deleting other documents (tickets, orders, holds, layaways) | — | Not supported |
| Adding a payment to an existing open document | — | Not supported |
| Vouchers / accounts payable | — | Not supported (CounterPoint has no AP module) |
| Landed cost | — | Not supported |
| Custom `USER_` tables | Not supported | Not supported |

Need something that isn't supported? Contact Rapid Support to request an enhancement quote.

### Items

| Method | Endpoint | Description |
|---|---|---|
| GET | `/Items` | Get all items with pagination |
| GET | `/Items/{itemNo}` | Get specific item |
| POST | `/Items` | Create new item |
| PUT | `/Items` | Create or update items in bulk, up to 500 per call |
| PUT | `/Items/{itemNo}` | Update item |
| GET | `/Items/{itemNo}/Inventory/{locationId}` | Get inventory for one item at one location |
| PATCH | `/Items/{itemNo}/Inventory/{locationId}` | Update one inventory record, including cost (returns 202). See [Updating Item Cost](#updating-item-cost) |
| PUT | `/Items/{itemNo}/Inventory/{locationId}` | Update or create inventory records for that one item and location (up to 500 records) |
| GET | `/Items/{itemNo}/CalculatedPrice` | Calculate the selling price (read-only). See [Calculated Price](#calculated-price) |
| GET | `/Items/{itemNo}/Prices` | Get the item's price records |
| PATCH / POST | `/Items/{itemNo}/Prices` | Update one price record. Send the full price row, including `PRC_1` |
| PUT | `/Items/{itemNo}/Prices` | Update or create price records (up to 500 records) |
| GET | `/ItemUnits` | Get units of measure |
| GET | `/ItemCategories` | Get item categories |
| GET | `/ItemCategories/{categoryCode}/SubCategories` | Get the subcategories for a category |
| GET | `/ItemTaxCategories` | Get item tax categories |
| GET | `/ItemAccountCodes` | Get item account codes |
| GET | `/ItemMixMatchCodes` | Get mix-and-match codes |

### Customers

| Method | Endpoint | Description |
|---|---|---|
| GET | `/Customers` | Get all customers with pagination |
| GET | `/Customers/{customerNo}` | Get specific customer |
| POST | `/Customers?workgroupId={workgroupId}` | Create a customer. See [Creating Customers](#creating-customers) |
| PATCH | `/Customers/{CustNo}` | Update one customer |
| PUT | `/Customers` | Update or create customers (up to 500 records) |
| PUT | `/2.0/Customers` | Same as above, with a per-customer result. See [Updating Customers](#updating-customers) |

### Documents (Orders, Tickets, etc.)

| Method | Endpoint | Description |
|---|---|---|
| GET | `/Documents` | Get open documents with filtering and pagination. With `documentType=O`, returns open orders only. See [Order List](#order-list) |
| GET | `/Documents/{docId}` | Get specific open document |
| POST | `/Documents` | Create new document. See [Document Types](#document-types) |
| DELETE | `/Documents/Quotes?ticketNumber={number}` | Permanently void an open quote. See [Voiding Quotes](#voiding-quotes) |
| PUT | `/DocumentsOM` | Update status and quantities on an existing document. Totals are not recalculated |
| GET | `/DocumentHistory` | Get completed tickets. Always send `StartDate` and `EndDate` (filters on ticket date) |

### Inventory

| Method | Endpoint | Description |
|---|---|---|
| GET | `/ItemInventory` | Get inventory levels with pagination |
| GET | `/ItemPrices` | Get pricing information |
| POST | `/InventoryAdjustments` | Change stock quantities by posting an inventory adjustment. Each adjustment needs a reason code |
| POST | `/TransferOut?workgroupId={workgroupId}` | Create an inventory transfer out. `workgroupId` is optional. See [Creating Transfers](#creating-transfers) |
| GET | `/InventoryAdjustmentHistory` | Get inventory adjustment history, filtered by event date |
| GET | `/TransferHistory` | Get received (posted) inventory transfers, filtered by event date. Send `StartDate` and `EndDate`; with no dates, the range defaults to the current moment and typically returns nothing |

### Stores

| Method | Endpoint | Description |
|---|---|---|
| GET | `/Stores` | Get all stores, including store addresses |
| GET | `/Stores/{storeId}` | Get specific store |
| GET | `/Stores/{storeId}/Stations` | Get the stations for a store |

### Purchasing

| Method | Endpoint | Description |
|---|---|---|
| GET | `/PurchaseOrders` | Get open purchase orders with pagination. Only POs with open lines are returned; fully received POs are not |
| GET | `/Receivings` | Get receiving documents. Accepts `Page`, `PageSize`, `WorkgroupId`, `Keyword` and `Include` only |
| POST | `/PurchaseRequests?workgroupId={workgroupId}` | Create purchase requests (send a list) |
| POST | `/PurchaseRequests/Validate` | Check a purchase request without creating it |

> **Note:** `POST /PurchaseRequests` can partially succeed. It returns HTTP 200 even if some requests in the list fail, so always check the `ErrorCode` on each result.

### Vendors

| Method | Endpoint | Description |
|---|---|---|
| GET | `/Vendors` | Get vendors |

### Updating Item Cost

Item cost is stored on the inventory record of an item at a location. Use `PATCH /Items/{itemNo}/Inventory/{locationId}` with the fields to change.

```json
{
  "ITEM_NO": "10000",
  "LOC_ID": "27",
  "LST_COST": 3.11,
  "STD_COST": 4.22
}
```

- Only `LST_COST` (last cost) and `STD_COST` (standard cost) are saved. `AVG_COST` and `LST_AVG_COST` (average cost) are accepted but ignored. Counterpoint calculates average cost, and it can't be set through the API.
- A field that is left out keeps its current value.
- `PUT` takes a list, but every record in the list is applied to the one item and location in the address. The body's `ITEM_NO` and `LOC_ID` are required, but the address decides which record is changed. It is not a way to update many items or locations. To change the cost of many items, send one `PATCH` per item and location.
- A `PUT` list over 500 records is rejected with HTTP 500 ("The maximum number of items that can be updated at once is 500") and nothing is saved.

### Calculated Price

`GET /Items/{itemNo}/CalculatedPrice` returns the price Counterpoint would charge. It does not change any price.

| Parameter | Description |
|---|---|
| `storeId` | Required. The store the sale is made in. An unknown store returns 404. |
| `qty` | Quantity. Default: 1. |
| `unit` | Selling unit. Use an alternate unit of the item (for example `12 Case`) to price by that unit. The price is the stock price multiplied by the units in the alternate unit. An unknown unit is not rejected. The stock unit price is returned. |
| `custNo` | Customer number. Price rules that apply to that customer are applied. An unknown customer is not rejected. The normal price is returned. |
| `dim1`, `dim2`, `dim3` | Grid dimensions. These do not select a dimension price. The price starts from the item's own price, and dimensions only matter to price rules that filter on them. |
| `promoCode` | Requires a custom stored procedure, `USER_SP_GET_PRICE_BY_PROMO_COD`, that is not part of the standard install. Without it the call fails with HTTP 500. Leave `promoCode` out unless that procedure has been created. |

Example: `GET /Items/10000/CalculatedPrice?qty=2&storeId=01`

```json
{ "UnitPrice": 2.5, "ExtPrice": 5.0, "Quantity": 2 }
```

To change prices, use `PATCH` or `POST /Items/{itemNo}/Prices`. Sending a price for a dimension that has no price row does not create a row. The call returns 202 and changes the item's own price instead.

### Creating Transfers

`POST /TransferOut` creates an inventory transfer out. Add `workgroupId` to the query to choose the workgroup used for the transfer number. Without it, the signed-in user's workgroup is used.

```json
POST /TransferOut?workgroupId=1
{
  "XFER_NO": "(AUTO-ASSIGN)",
  "FROM_LOC_ID": "MAIN",
  "TO_LOC_ID": "STORE2",
  "IM_XFER_OUT_LIN": [
    {
      "ITEM_NO": "10001",
      "XFER_QTY": 2,
      "XFER_UNIT": "EACH",
      "IM_XFER_OUT_SER": [],
      "IM_XFER_OUT_CELL": []
    }
  ]
}
```

A successful call returns HTTP 200 with the saved transfer header, including the assigned `XFER_NO` and `BAT_ID`:

```json
{ "XFER_NO": "100245", "BAT_ID": "BATCH1", "FROM_LOC_ID": "MAIN", "TO_LOC_ID": "STORE2" }
```

The request is checked before a transfer number is used. It returns HTTP 400 when:

- The body, `FROM_LOC_ID`, `TO_LOC_ID`, or lines are missing.
- A location doesn't exist, or the From and To locations are the same.
- An item or unit is unknown, or the unit isn't assigned to the item.
- A line or cell quantity is negative (zero is allowed).
- A serial number is unknown, not at the From location, or not available.

### Creating Customers

- Send `workgroupId` in the query. Each workgroup in CounterPoint can point to a **template customer** that new customers are copied from. If the workgroup names a template customer that doesn't exist, the call fails with "Object reference not set to an instance of an object." Create the template customer, or clear the template on the workgroup, in CounterPoint.
- The smallest working body is `{"CUST_NAM_TYP":"P","FST_NAM":"First","LST_NAM":"Last"}`.
- `CustomFields` must be sent as an object (`{}`), not a list. A list returns HTTP 400.
- A successful call returns HTTP 201 with the full customer, including the new `CUST_NO`. Read the number from the response body. The `Location` header shows "(AUTO-ASSIGN)" instead of the number.

### Updating Customers

**One customer:** `PATCH /Customers/{CustNo}` with the fields to change.

```json
{ "CUST_NO": "00-10000", "ADRS_1": "1234 My Drive" }
```

**Many customers:** `PUT /Customers` with a list (up to 500 records; the limit is the `MaxCustomerUpsertSize` setting and can differ per installation). A list over the limit is rejected with HTTP 500 and nothing is saved.

- `PUT` creates a customer when the `CUST_NO` does not exist. A mistyped `CUST_NO` creates a new customer instead of failing.
- Version 1 stops the whole call with HTTP 500 at the first bad record.

**Version 2.0:** `PUT /2.0/Customers`. Sending only the header `x-api-version: 2.0` to `/Customers` does not select it and runs version 1. Version 2.0 processes every record and returns an object:

```json
{
  "ErrorCode": "ERROR_INVALID_DATA",
  "ERROR_DESCRIPTION": ["Customer No: V2-FAIL-1 Error: Terms code is required for A/R customers."],
  "Data": [ { "CUST_NO": "00-10000" } ]
}
```

- `ErrorCode` is `SUCCESS` when every record was saved.
- Failed records are listed in the messages and are not created. Saved records are in `Data`.
- A partial failure still returns HTTP 200, so always check `ErrorCode`.

---

## Section 5: Working with Orders

### Document Types

`POST /Documents` creates the document type you send in `DOC_TYP`:

| DOC_TYP | Creates |
|---|---|
| `T` | Ticket |
| `O` | Order |
| `H` | Hold |
| `Q` | Quote |
| `L` | Layaway. See [Creating Layaways](#creating-layaways) |

Orders, holds, and quotes stay open in CounterPoint, so staff can review and finalize them there.

- **Converting a quote:** there's no call that converts a quote into an order or layaway. Read the quote with `GET /Documents/{docId}`, post a new order with the same lines, then remove the quote with `DELETE /Documents/Quotes`.
- **Misc charges:** misc charges (such as shipping or a fuel charge) save on tickets and orders, but not on quotes or holds.
- **Voiding or deleting:** open quotes can be voided with `DELETE /Documents/Quotes`. Other document types can't be voided or deleted through the API. Do that in CounterPoint.
- **Prices:** price rules aren't applied when a document is created, so send the price on each line. `GET /Items/{itemNo}/CalculatedPrice` returns the rule price to send. See [Calculated Price](#calculated-price).
- **Batch:** `BAT_ID` in the request isn't used. The API uses the user's batch, then the workgroup's, then `DEFAULT`. To use a dedicated batch, assign one to the API user in CounterPoint.
- **Sales rep:** `SLS_REP` defaults to the API user when it's left out. You can send a valid `SLS_REP`, but it can't be blank.

### Creating Layaways

Layaway requests (`DOC_TYP` = `L`) are checked before anything is saved or a document number is used. A request that breaks these rules returns HTTP 400:

| Field | Rule |
|---|---|
| `PS_DOC_LIN[].LIN_TYP` | Must be `L` |
| `PS_DOC_HDR_MISC_CHRG[].TOT_TYP` | Must not be `O` (use `L`) |
| `PS_DOC_TAX[].TAX_DOC_PART` | Must not be `O` (use `L`) |

For tax on a layaway, send `PS_TAX` with `LWY_TAX_AMT` and `LWY_NORM_TAX_AMT`, and one `PS_DOC_TAX` row with `TAX_DOC_PART` = `L`. A payment line isn't required. The minimum due comes from the store's layaway deposit settings in CounterPoint (`MIN_LWY_DEP_AMT` and `MIN_LWY_DEP_PCT`), not from the request.

Example error when a line has the wrong type:

```json
{
  "ErrorCode": "ERROR_INVALID_REQUEST_DATA",
  "ERROR_DESCRIPTION": "A layaway accepts only line type \"L\". The line for item 10001 has line type \"F\". (Parameter 'PS_DOC_LIN.LIN_TYP')"
}
```

### Voiding Quotes

`DELETE /Documents/Quotes?ticketNumber={number}` permanently removes an open quote, the same as Delete Quote on CounterPoint's Recall Quote screen. It can't be undone. URL-encode numbers that contain spaces (`%20`) or slashes (`%2F`).

```http
DELETE /Documents/Quotes?ticketNumber=Q-10045
```

Response (HTTP 200):

```json
{ "DOC_ID": 123456, "TKT_NO": "Q-10045" }
```

| Case | Status | `ERROR_DESCRIPTION` |
|---|---|---|
| Blank number | 400 | A quote number is required. |
| Unknown number (including a quote already voided or recalled) | 404 | Quote Q-10045 was not found. |
| Not a quote | 400 | Document Q-10045 is not a quote. |
| Number shared by several quotes | 400 | More than one quote has the number Q-10045. Nothing was removed. |
| Quote has a payment | 400 | Quote Q-10045 has a payment and cannot be voided. |

### Order List

`GET /Documents?documentType=O` returns only open orders (document status `O`) that have at least one line, sorted newest first (`DOC_ID` descending). The filter is applied before paging, and the default page size is 50.

Each order header includes `_IS_LOCKED`, which shows whether the order is open somewhere else. When `_LOCK_STATUS_UNAVAILABLE` is `true`, the lock check failed or took longer than 3 seconds, so treat `_IS_LOCKED` as unknown.

### Orders vs. Layaways

Order lines (including special order lines) and layaway lines can't be on the same document. If a request includes both, CounterPoint splits them into two separate documents. For ecommerce and other integrations, we recommend creating every transaction as an order so one transaction in your system matches one document in CounterPoint.

### Open vs. Completed Orders

- **Open documents** (orders, layaways, holds, quotes) are returned by `GET /Documents`.
- **Completed tickets** move to history and are no longer returned by `GET /Documents`. Use `GET /DocumentHistory` instead.
- Always send `GET /DocumentHistory` a `StartDate` and `EndDate`. Without them, only the current day is searched. The dates filter on the ticket date, and the time of day is ignored.
- To pull a single day, send the same date for both (for example, `StartDate=2026-11-23&EndDate=2026-11-23`). The whole day is included.
- `GET /DocumentHistory` doesn't filter by store. To limit history to one store, filter the returned records on `STR_ID` after the call.
- `CUST_PO_NO` (customer PO number) is returned on both open documents and completed tickets whenever a value is stored.

### Document Status

Send `include=true` to get the document's current status in `PS_DOC_HDR_DOC_STAT` (for example, `DOC_STAT` = `O` for open):

```bash
curl -X GET "https://rapid.cpapi.com/Documents/{docId}?include=true" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "x-api-key: YOUR_API_KEY"
```

CounterPoint only creates a status row for **orders and layaways**. Quotes, holds, and other document types have no status, so `PS_DOC_HDR_DOC_STAT` won't appear in their responses. This is expected.

### Custom Fields

- Custom fields added to the standard CounterPoint document tables come back in the `CustomFields` section of the `_EXT` objects on open documents (`GET /Documents`), for example `PS_DOC_HDR_EXT.CustomFields` and `PS_DOC_LIN_EXT.CustomFields`.
- `GET /DocumentHistory` does **not** return `CustomFields`. Its `_EXT` objects (`PS_TKT_HIST_EXT` and `PS_TKT_HIST_LIN_EXT`) carry only their key columns.
- Separate custom tables (tables starting with `USER_`) are **not** returned by the API.
- Profile fields (`PS_DOC_HDR_PROF` on open documents, `PS_TKT_HIST_PROF` on completed tickets) are stored in a separate, optional record. If nothing has been entered in them, the record doesn't exist and the API returns an empty result (`[]`). This is expected, not an error.

### Avoiding Duplicate Documents

The API doesn't support idempotency keys, so a retried `POST /Documents` can create a duplicate. To prevent this:

1. Put a unique ID from your system in the `REF` field of every document you create.
2. Log the `REF`, the request time, and the response for every call. The API doesn't keep its own change log.
3. If a request times out, **don't resend it right away.** Query `GET /Documents` for a short window around the send time and check for your `REF` value. Only retry if it isn't there.

### Tax

The API **does not calculate tax.** It saves the tax amounts you send. Every document that carries tax needs both a `PS_TAX` block and exactly one `PS_DOC_TAX` row, matched to the document type:

| Document | `PS_DOC_TAX` row | `PS_TAX` fields |
|---|---|---|
| Order | `TAX_DOC_PART` = `O`, with `TAX_AMT`, `NORM_TAX_AMT`, `AUTH_COD`, `RUL_COD` | `ORD_TAX_AMT`, `ORD_NORM_TAX_AMT` |
| Ticket | `TAX_DOC_PART` = `S`, with `TAX_AMT`, `NORM_TAX_AMT`, `AUTH_COD`, `RUL_COD` | `SAL_TAX_AMT`, `SAL_NORM_TAX_AMT` |
| Layaway | `TAX_DOC_PART` = `L`, with `TAX_AMT`, `NORM_TAX_AMT`, `AUTH_COD`, `RUL_COD` | `LWY_TAX_AMT`, `LWY_NORM_TAX_AMT` |

`PS_DOC_TAX` sets the tax amount stored on the document. `PS_TAX` sets the tax override flag. `PS_TAX` is request-only: it doesn't come back as its own key in responses. The tax shows in `PS_DOC_TAX` and the header totals.

- If the `PS_DOC_TAX` row is missing, the document saves with zero tax and the total won't include tax.
- If `PS_TAX` is missing, the tax amount in the totals shows 0 even though the total includes the tax.
- Send **exactly one** tax row for the document's part. If you send several, only the first row's amount is stored as the tax, but the total adds all of them.
- A `PS_DOC_TAX` list with no row for the document's part returns HTTP 500.
- Put the tax code in `TAX_COD` and the override reason in `TAX_OVRD_REAS` on the document header.

**Tax override flag:**

- Charged tax equals normal tax: no override.
- Any difference, including a charged tax of 0: amount override (`A`).
- Exempt (`E`) is not stored for documents created through the API.

**Example:** an order with charged tax of 10.00 and normal tax of 0.00 on a 100.00 subtotal. Send `ORD_TAX_AMT` 10 / `ORD_NORM_TAX_AMT` 0 in `PS_TAX`, and `TAX_AMT` 10 / `NORM_TAX_AMT` 0 on the order tax row. The order is stored with tax 10.00, total 110.00, override `A`.

**Don't send a totals block.** The API builds the document totals itself, and sending them causes an error.

**Line-level tax:** neither the API nor CounterPoint splits the tax across lines. `TAX_AMT_ALLOC` and `NORM_TAX_AMT_ALLOC` are saved as sent and stay 0 if you leave them out. They don't change the document tax or total, but line-level reports use them, so we recommend allocating the tax proportionally on your side. For example, 10.00 of tax over lines of 60.00 and 40.00 would be 6.00 and 4.00, with any rounding remainder on the last line.

**Line taxable flags:** if a line's `IS_TXBL` is different from its `NORM_IS_TXBL`, the document totals count that line as overridden.

### Payments and Deposit Tickets

- Payments are included on a new document in `PS_DOC_PMT`. Adding a payment to an existing open order or layaway isn't currently supported.
- When an order includes a payment, the API creates the deposit ticket automatically. You don't need to send anything ticket-specific. The tax code and override reason are copied to the deposit ticket, all tax stays on the order, and the order's amount due is reduced by the deposit.
- The request must include a valid cash drawer (`DRW_ID`) for the store, and the payment line must be complete. Either one missing makes the request fail. If you're unsure which fields to send, ask Rapid Support for a sample payment from your CounterPoint.
- Card payments can be processed from the practice company if the card processor is set up there, but they're normally tested on live, where the processor is known to work.

### Shipping Charges

Send shipping as a miscellaneous charge in `PS_DOC_HDR_MISC_CHRG`, using the miscellaneous charge number your CounterPoint is set up to use for shipping (ask your CounterPoint administrator or Rapid Support if you're not sure which one). The charge is added to the total, and no tax is calculated on it. Misc charges save on tickets and orders, but not on quotes or holds.

```json
"PS_DOC_HDR_MISC_CHRG": [
  {
    "MISC_CHRG_NO": {YourShippingChargeNo},
    "MISC_TYP": "A",
    "MISC_AMT": 12.50
  }
]
```

### Field Requirements

| Field | Requirement |
|---|---|
| `NAM_TYP` | Required on both `SHIP_TO_CONTACT` and `BILL_TO_CONTACT`. `P` = person, `B` = business. Omitting it on either returns HTTP 500: `Cannot insert the value NULL into column 'NAM_TYP'` |
| `PS_DOC_LIN_PRICE` | Send it on every line, with `UNIT_PRC`, and keep sending `PRC` on the line. Without it, the line and document totals are calculated from zero |
| `TAX_COD`, `TAX_OVRD_REAS`, `AUTH_COD`, `RUL_COD` | 10 characters maximum |
| `CNTRY` | 20 characters maximum. Longer values are rejected |
| `STATE` | Use the two-letter state abbreviation (for example, `CA`, not `California`) so addresses match existing customer records and duplicates aren't created |

---

## Section 6: Error Handling

The API uses standard HTTP status codes and returns detailed error information.

**Error response format:**

```json
{
  "errorCode": "ERROR_INVALID_REQUEST_DATA",
  "message": "The request data is invalid",
  "details": "Additional error details here"
}
```

### HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | OK — Success |
| 201 | Created — Record created (for example, a new customer) |
| 202 | Accepted — Update saved (for example, a price or inventory update) |
| 400 | Bad Request — Invalid request data |
| 401 | Unauthorized — Authentication required or invalid, including a wrong password or a user with no password |
| 403 | Forbidden — Insufficient permissions |
| 404 | Not Found — Resource not found |
| 500 | Internal Server Error |

> **Note:** An unknown `USR_ID` or gift card code on `POST /Documents` returns HTTP 400, for example `Value does not exist: JSMITH (Parameter 'USR_ID')`. Some other invalid input (an unknown customer, a bad reason code, an underpaid ticket, a list over the 500-record limit) currently comes back as HTTP 500 instead of 400. A failed document create may also take a document number, leaving a gap in the numbering. Validating data before you send it avoids both.

---

## Section 7: Error Codes

### Authentication & Authorization

| Code | Description |
|---|---|
| `ERROR_UNAUTHORIZED` | User is not authorized to access the resource |
| `ERROR_INVALID_APIKEY` | The provided API key is invalid |
| `ERROR_INVALID_LOGIN_CREDENTIALS` | Username or password is incorrect |
| `ERROR_INVALID_ROLE_PERMISSIONS` | User does not have sufficient permissions |

### Data & Validation

| Code | Description |
|---|---|
| `ERROR_MISSING_REQUIRED_DATA` | Required fields are missing from the request |
| `ERROR_INVALID_DATA` | The provided data is invalid or malformed |
| `ERROR_INVALID_REQUEST_DATA` | The request structure or format is invalid |
| `ERROR_RECORD_NOT_FOUND` | The requested record does not exist |
| `ERROR_PROPERTY_NOT_SET` | A required property has not been set |

### Document & Transaction

| Code | Description |
|---|---|
| `ERROR_DOCUMENT_NOT_FULLY_PAID` | Operation requires the document to be fully paid |
| `ERROR_NOT_PURE_ORDER` | Operation can only be performed on pure orders |
| `ERROR_DOCUMENT_HAS_SHIPPING_ADDRESS` | Document already has a shipping address |
| `ERROR_DOCUMENT_HAS_BILLING_ADDRESS` | Document already has a billing address |
| `ERROR_DOCUMENT_BILLING_ADDRESS_NOT_FOUND` | Document does not have a billing address |
| `ERROR_DOCUMENT_SHIPPING_ADDRESS_NOT_FOUND` | Document does not have a shipping address |
| `ERROR_INVALID_LIN_TYP` | Invalid line type specified |
| `ERROR_INVALID_CONTACT_ID` | The provided contact ID is invalid |

### Payment

| Code | Description |
|---|---|
| `ERROR_INVALID_GIFTCARD_PAYMENT` | Gift card payment is invalid |
| `ERROR_AR_PAYMENT_FAILED` | Accounts receivable payment failed |

### User Management

| Code | Description |
|---|---|
| `ERROR_PASSWORD_EXPIRED` | User password has expired |

### System

| Code | Description |
|---|---|
| `ERROR_DATA_UNABLE_TO_POST` | Unable to post data to the system |
| `ERROR_INTERNAL_SERVER_ERROR` | An internal server error occurred |
| `ERROR_UNKNOWN` | An unknown error occurred |
| `SUCCESS` | Operation completed successfully |

---

## Section 8: Examples

### Complete Authentication Flow

```javascript
const tokenResponse = await fetch(
  "https://rapid.cpapi.com/Authentication/Token",
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-api-key": "YOUR_API_KEY",
    },
    body: JSON.stringify({
      username: "RAPIDPOS.RAPID",
      password: "your_password",
    }),
  }
);

const tokenData = await tokenResponse.json();
const accessToken = tokenData.accessToken;

const itemsResponse = await fetch(
  "https://rapid.cpapi.com/Items?Page=1&PageSize=10",
  {
    headers: {
      Authorization: `Bearer ${accessToken}`,
      "x-api-key": "YOUR_API_KEY",
    },
  }
);

const items = await itemsResponse.json();
console.log(items);
```

### GET /DocumentHistory — Completed Tickets for a Date Range

```bash
# All completed tickets for November
curl -X GET "https://rapid.cpapi.com/DocumentHistory?StartDate=2026-11-01T00:00:00&EndDate=2026-11-30T23:59:59&Page=1&PageSize=100" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "x-api-key: YOUR_API_KEY"

# Completed tickets for a single day
curl -X GET "https://rapid.cpapi.com/DocumentHistory?StartDate=2026-11-23&EndDate=2026-11-23" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "x-api-key: YOUR_API_KEY"
```

### POST /Customers — Create a Customer

```bash
curl -X POST "https://rapid.cpapi.com/Customers?workgroupId=101" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "CUST_NAM_TYP": "P",
    "FST_NAM": "Jane",
    "LST_NAM": "Sample",
    "CustomFields": {}
  }'
```

A successful call returns HTTP 201 with the new customer, including its `CUST_NO`.

### POST /Documents — Create a Ticket

```bash
curl -X POST "https://rapid.cpapi.com/Documents" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "x-api-key: YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "STR_ID": "101",
    "STA_ID": "101-01",
    "DOC_TYP": "T",
    "DRW_ID": "1",
    "CUST_NO": "CASH",
    "TAX_COD": "LOCAL",
    "TKT_TYP": "T",
    "USR_ID": "RAPID",
    "SLS_REP": "RAPID",
    "TKT_DT": "2025-06-17T10:50:54",
    "PS_DOC_LIN": [
      {
        "LIN_SEQ_NO": 1,
        "LIN_TYP": "S",
        "PRC": 699.0,
        "ITEM_NO": "ADM-SCD",
        "DESCR": "Adams SC Driver, RH",
        "QTY_SOLD": 1.0,
        "QTY_UNIT": "EACH",
        "IS_TXBL": "Y",
        "UNIT_COST": 162.7644,
        "USR_ENTD_PRC": "Y",
        "PS_DOC_LIN_PRICE": [
          { "QTY_PRCD": 1, "UNIT_PRC": 699.0 }
        ]
      }
    ],
    "PS_DOC_PMT": [
      {
        "PAY_COD": "CASH",
        "AMT": 756.67,
        "FINAL_PMT": "N"
      }
    ],
    "PS_TAX": {
      "SAL_NORM_TAX_AMT": 0,
      "SAL_TAX_AMT": 0
    },
    "BILL_TO_CONTACT": {
      "NAM": "Walk-in Customer",
      "NAM_TYP": "P",
      "EMAIL_ADRS_1": "default@rapidpos.com"
    },
    "SHIP_TO_CONTACT": {
      "NAM": "Walk-in Customer",
      "NAM_TYP": "P",
      "FST_NAM": "Walk-in",
      "LST_NAM": "Customer",
      "ADRS_1": "123 Elm Street",
      "CITY": "San Diego",
      "STATE": "CA",
      "ZIP_COD": "99999",
      "CNTRY": "US"
    },
    "PS_DOC_HDR_MISC_CHRG": [
      {
        "MISC_CHRG_NO": 1,
        "MISC_TYP": "A",
        "MISC_AMT": 5
      }
    ],
    "PS_DOC_HDR_PROF": {
      "PROF_COD_1": "SAMPLE",
      "PROF_NO_1": 150,
      "PROF_ALPHA_1": "This is a sample",
      "PROF_DAT_1": "2025-06-25T17:49:24.367Z"
    }
  }'
```

### POST /Documents — Create a Sales Order

Store, station, drawer, tax, and pay codes must match your CounterPoint setup. This example sends tax collected by an online cart as an amount override (charged tax 4.41, normal tax 0). See [Tax](#tax).

```json
{
  "CUST_NO": "202-100000",
  "REF": "RAPID-TEST",
  "SHIP_DAT": "2025-08-01",
  "DOC_TYP": "O",
  "STR_ID": "202",
  "STA_ID": "202-01",
  "DRW_ID": "202-01",
  "TKT_TYP": "T",
  "USR_ID": "RAPID",
  "TAX_COD": "EC_WOOCOMM",
  "TAX_OVRD_REAS": "EC_WOOCOMM",
  "TKT_DT": null,
  "REQ_REPRICE": "Y",
  "PS_DOC_LIN": [
    {
      "ITEM_NO": "APL-UMB",
      "QTY_UNIT": "Each",
      "QTY_SOLD": 1,
      "LIN_TYP": "O",
      "PRC": 14.99,
      "PS_DOC_LIN_PRICE": [
        { "QTY_PRCD": 1, "UNIT_PRC": 14.99 }
      ]
    }
  ],
  "PS_DOC_PMT": [
    {
      "PAY_COD": "EC_WOOCOMM",
      "AMT": 56.35,
      "GFC_AUTHED": "N",
      "PS_DOC_PMT_PROMPT": [
        {
          "PROMPT_TXT": "Enter Ref/Auth",
          "PROMPT_VAL": "81047671168"
        }
      ]
    }
  ],
  "PS_DOC_TAX": [
    {
      "AUTH_COD": "EC_WOOCOMM",
      "RUL_COD": "EC_WOOCOMM",
      "TAX_DOC_PART": "O",
      "TAX_AMT": 4.41,
      "NORM_TAX_AMT": 0
    }
  ],
  "PS_TAX": {
    "ORD_NORM_TAX_AMT": 0,
    "ORD_TAX_AMT": 4.41
  }
}
```

**Key fields reference:**

| Field | Notes |
|---|---|
| `CUST_NO` | Customer number for the order |
| `CUST_PO_NO` | Customer PO number. Returned on open documents and completed tickets |
| `REF` | External reference or web order number. Use a unique value so you can check for duplicates |
| `SHIP_DAT` | Requested ship date |
| `DOC_TYP` | `T` = Ticket, `O` = Order, `H` = Hold, `Q` = Quote, `L` = Layaway. See [Document Types](#document-types) |
| `STR_ID` / `STA_ID` / `DRW_ID` | Store, station, and drawer IDs |
| `USR_ID` | CounterPoint user ID. An unknown user returns HTTP 400 |
| `SLS_REP` | Sales rep. Defaults to the API user when left out; can't be blank |
| `TAX_COD` / `TAX_OVRD_REAS` | Tax code and override reason (10 characters max) |
| `PS_TAX` / `PS_DOC_TAX` | Both required for tax. See [Tax](#tax) |
| `NAM_TYP` | Required on `BILL_TO_CONTACT` and `SHIP_TO_CONTACT` when you send them. `P` = person, `B` = business |
| `TKT_DT` | Set to `null` to let CounterPoint assign the ticket date. A value you send is kept as sent |
| `REQ_REPRICE` | `Y` recalculates prices on hold-and-recall |
| `PS_DOC_LIN_PRICE` | Required on every line, with `UNIT_PRC`. Without it, the line saves at $0.00 |
| `GFC_AUTHED` | Gift card authorized flag |
| `PROMPT_VAL` | Payment reference or auth number |

---

## Section 9: FAQ

### What the API covers

**Does the Rapid CP API return data from custom tables?**
No. The API reads standard Counterpoint tables only. Custom tables (`USER_` tables), such as a delivery or dispatch table built for your site, aren't returned. Getting that data through the API requires a customization, which we quote separately.

**Does DocumentHistory include custom fields?**
No. The `GET /DocumentHistory` response returns standard document fields only. Custom fields on completed documents can be added as a customization.

**Can I write or update data through the API?**
Only through the API's existing functions. Those functions contain the business logic that keeps your Counterpoint data accurate, and the API doesn't allow writes any other way. If you need an update the API doesn't support yet, we can add it as a customization.

**How do I know if the API covers what I need?**
Before you sign up, send us the data your app or integration needs (tables, fields, and whether you need open documents, completed documents, or both). We'll review it, confirm what the API returns today, and quote anything it doesn't. This review is consulting and is billed at our time and materials (T&M) rates.

**How are API customizations quoted and billed, and what if it doesn't work out?**
If you need an API customization, we'll work with you to understand the need, then quote it in one of five effort levels, from Extra Small to Extra Large, with a low and high estimate. We progress bill monthly for actual time used, and we won't go past the high estimate without your approval.

If the API ends up not doing what you got it for, or the customizations you'd need cost more than you want to spend, you can cancel the service at any time.

### Connecting and setup

**Why am I getting no records back?**
Check that you're sending both the `x-api-key` header and a bearer token. Then widen your `StartDate`/`EndDate` range. The field the dates filter on depends on the endpoint (see [About Date Filters](#about-date-filters)), so an empty result can mean no record falls in that window.

**My cloud integration can't connect. Why?**
A `https://[server-name]:[port]/` address only works inside your network. Cloud services need a public `rapidextras.com` URL. See [Private vs. Public URL](#private-vs-public-url).

**How do I switch between my practice and live companies?**
Request a new token using the other company alias in the username. The URL and API key stay the same.

**Is there a practice-only API key?**
No. One key serves both companies, and the company is chosen when you log in.

**Can an API update be tested in my practice company before it goes to live?**
No. One API install serves both companies, so an update changes both at the same time. You can test in your practice company as soon as it's released.

**Can an API key or user be limited to certain functions?**
No. The API doesn't check the CounterPoint user's security on individual endpoints, so any connection can use every write endpoint. See [Permissions](#permissions). Restricting writes by area would be custom work, which we can quote.

**Is there a rate limit?**
No. There's no call-rate limit. Reads return up to 250 records per page.

**Why did `PageSize=500` return only 250 records?**
The maximum page size is 250 unless the installation changed it. Larger requests are reduced to the maximum. Read the remaining records with `Page`.

**Why am I getting HTTP 401 when my integration worked before?**
The password check was corrected in v2.00.00. A wrong password used to be accepted for an existing user, and now it returns HTTP 401. Check that your integration sends the correct password. Signing in as a user with no password also returns HTTP 401 (it used to return HTTP 400).

**Can I identify which device made a change?**
Yes. Send the optional `X-Device-Id`, `X-Device-Name`, `X-Device-Serial` and `X-Device-Imei` headers. See [Device Identification Headers](#device-identification-headers).

**Does the API keep a log of what changed?**
No. Your integration should log what it sends and what comes back.

**Do I need an install on every server?**
Usually not. See [Multi-Site](#multi-site).

### Items, prices and inventory

**How do I pull only active items, or only the items meant for my website?**
`GET /Items` filters by date range and keyword only. Each item's status (`STAT`) and ecommerce flag (`IS_ECOMM_ITEM`) are returned on every item, so filter on your side. These fields only help if they're kept up to date in CounterPoint.

**What page size should I use to pull my full item catalog?**
Use the maximum, 250 unless your installation changed it, and page through with `Page`. After the first full pull, use the date filter to pull only items changed since your last sync.

**Can I update prices in bulk?**
Yes. `PUT /Items` accepts up to 500 items per call, and `PUT /Items/{itemNo}/Prices` accepts up to 500 price records. When updating prices with `PATCH /Items/{itemNo}/Prices`, always send the full price row, including `PRC_1`.

**How do I get the price Counterpoint would charge, including price rules?**
Use `GET /Items/{itemNo}/CalculatedPrice` with `storeId`, plus `qty`, `unit` or `custNo` as needed. It only reads and doesn't change any price. See [Calculated Price](#calculated-price).

**Why does `promoCode` return an error?**
It needs a custom stored procedure that is not part of the standard install. Leave the setting out.

**Can I update item costs?**
Yes. Last cost and standard cost are updated with `PATCH /Items/{itemNo}/Inventory/{locationId}`, one item and location per call. See [Updating Item Cost](#updating-item-cost).

**Why did my cost update not change the average cost?**
Only last cost and standard cost can be set. Average cost is calculated by Counterpoint.

**Can I change stock quantities?**
Yes, by posting an inventory adjustment with `POST /InventoryAdjustments`. Each adjustment needs a reason code.

**Can I create an inventory transfer?**
Yes, with `POST /TransferOut`. See [Creating Transfers](#creating-transfers).

**Why was my transfer rejected with HTTP 400?**
The request is checked before a transfer number is used. Check the locations, items, units, quantities and serial numbers against the rules in [Creating Transfers](#creating-transfers).

**Should I test bulk changes first?**
Yes. Run every bulk change in your practice company first and check the results before running it on live.

### Documents and customers

**Can I create draft orders, holds or quotes?**
Yes. `POST /Documents` creates a ticket, order, hold or quote, depending on `DOC_TYP`. Orders, holds and quotes stay open so staff can review and finalize them in CounterPoint. See [Document Types](#document-types).

**Can I create layaways?**
Yes. Every line must be line type `L`, and misc charge and tax rows must use `L`, not `O`. A request that breaks these rules returns HTTP 400 before anything is saved. See [Creating Layaways](#creating-layaways).

**Can I void a quote?**
Yes. `DELETE /Documents/Quotes?ticketNumber={number}` permanently removes an open quote. It can't be undone. See [Voiding Quotes](#voiding-quotes).

**Can the API convert a quote into an order?**
No. Read the quote with `GET /Documents/{docId}`, post a new order with the same lines, then remove the quote with `DELETE /Documents/Quotes`.

**Can I add a misc charge, like a fuel charge, to a quote or hold?**
No. Misc charges save on tickets and orders, but not on quotes or holds.

**Can I void or delete a document?**
Open quotes can be voided with `DELETE /Documents/Quotes`. Tickets, orders, holds and layaways can't be voided or deleted through the API. Do that in CounterPoint.

**Why don't I see all my orders in `GET /Documents?documentType=O`?**
The order list returns only open orders that have at least one line, newest first. See [Order List](#order-list).

**What does `_LOCK_STATUS_UNAVAILABLE` mean on an order?**
When it's `true`, the API couldn't check in time whether the order is locked, so treat `_IS_LOCKED` as unknown.

**Why does `POST /Documents` return "Value does not exist"?**
The `USR_ID` or gift card code in the request doesn't exist in CounterPoint. Check the value named in the message.

**Can I post a receiver?**
No. Receivers are posted in CounterPoint so someone can review them first.

**Why doesn't my document get the price-rule price?**
Price rules aren't applied when a document is created. Send the price on each line. `GET /Items/{itemNo}/CalculatedPrice` returns the rule price to send.

**Which batch does the API use for documents?**
The API user's batch, then the workgroup's, then `DEFAULT`. `BAT_ID` in the request isn't used. To use a dedicated batch, assign one to the API user in CounterPoint.

**Why does customer create fail with "Object reference not set to an instance of an object"?**
The workgroup you sent points to a template customer that doesn't exist. Create the template customer, or clear the template on the workgroup, in CounterPoint. See [Creating Customers](#creating-customers).

**Why does customer create return HTTP 400 for CustomFields?**
`CustomFields` must be an object (`{}`), not a list.

**Can I update customers?**
Yes. Use `PATCH /Customers/{CustNo}` for one customer, or `PUT /Customers` or `PUT /2.0/Customers` for up to 500. See [Updating Customers](#updating-customers).

**Why did a customer update create a new customer?**
`PUT /Customers` creates any customer whose `CUST_NO` does not exist. Check the `CUST_NO` for typos, or use `PATCH /Customers/{CustNo}`, which only updates.

**Can I add a payment to an existing order or layaway?**
Not currently. Payments can only be included when the document is created.

**Why does my order have zero tax?**
The API doesn't calculate tax. Send one `PS_DOC_TAX` row for the document's part (`O` for orders, `S` for tickets, `L` for layaways) with the tax amount, plus `PS_TAX`. See [Tax](#tax).

**My order failed with a duplicate-key error. Why?**
Most often this means a totals block was sent. Leave it out; the API builds the totals itself.

**Why did my one transaction turn into two documents?**
Order lines and layaway lines can't be on the same document, so CounterPoint splits them. Send everything as order lines.

**Why don't I see a completed order in /Documents?**
Completed tickets move to history. Use `GET /DocumentHistory` with a `StartDate` and `EndDate`.

### Purchasing and accounting

**Does CounterPoint have a vendor bill or AP voucher?**
No. CounterPoint has no accounts payable module. Purchase orders and receivings are available through the API, and vendor bills are normally created in your accounting system from the receiving.

**Can the API create purchase orders?**
No. The API can read open purchase orders and receivings, and can create purchase requests (`POST /PurchaseRequests`), which are reviewed and converted to purchase orders in CounterPoint.

### Other

**Can I use RunReport or RunExport?**
These are used by Rapid's report-automation connector and aren't meant for general use.

**Can Rapid add a trigger to copy a field somewhere the API can read it?**
We don't recommend it. Custom triggers on CounterPoint's own tables aren't supported and can cause problems with CounterPoint updates and posting. Check with Rapid Support first, because the API may already return the field you need (for example, `CUST_PO_NO` is returned on completed tickets when a date range is sent).

---

## Conclusion

The Rapid CounterPoint API provides a flexible REST interface for integrating your NCR CounterPoint data with mobile applications, e-commerce platforms, and third-party systems. Before go-live, confirm your environment meets the system requirements, obtain your API key from Rapid Support, and validate authentication against your CounterPoint instance.

For assistance with setup, endpoint usage, or troubleshooting, contact Rapid Support.
