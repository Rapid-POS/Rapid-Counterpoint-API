# Rapid CP API v2.00.00 Release Notes

**Release Date:** {{Month Day, Year}}

_Corrected Basic authentication, stricter layaway and transfer-out validation, a new endpoint for voiding quotes, device identification headers, and order list fixes._

Sample values are illustrative.

## Breaking Changes

### Basic authentication

The password check is corrected. Previously, a wrong password could be accepted for an existing user. Requests with a wrong password now return **HTTP 401 Unauthorized**. Confirm that your integration sends the correct password before upgrading.

### `GET /Documents?documentType=O`

The order list now returns only open orders (document status `O`) that have at least one line, sorted newest first (`DOC_ID` descending). The filter is applied before paging, and the default page size is 50. Update any integration that relies on this call to return other orders or a different sort order.

### `POST /Documents` (layaways)

Layaway requests (`DOC_TYP` = `L`) are now validated before anything is saved or a document number is used. Invalid requests return **HTTP 400 Bad Request**.

| Field | Rule |
|---|---|
| `PS_DOC_LIN[].LIN_TYP` | Must be `L` |
| `PS_DOC_HDR_MISC_CHRG[].TOT_TYP` | Must not be `O` (use `L`) |
| `PS_DOC_TAX[].TAX_DOC_PART` | Must not be `O` (use `L`) |

**Example**

Only the validated fields are shown. This is not a complete request.

```http
POST /Documents
```

```json
{
  "DOC_TYP": "L",
  "PS_DOC_LIN": [ { "ITEM_NO": "10001", "LIN_TYP": "L" } ],
  "PS_DOC_HDR_MISC_CHRG": [ { "TOT_TYP": "L" } ],
  "PS_DOC_TAX": [ { "TAX_DOC_PART": "L" } ]
}
```

Error response when a line has the wrong type:

```json
{
  "ErrorCode": "ERROR_INVALID_REQUEST_DATA",
  "ERROR_DESCRIPTION": "A layaway accepts only line type \"L\". The line for item 10001 has line type \"F\". (Parameter 'PS_DOC_LIN.LIN_TYP')"
}
```

### `POST /TransferOut` (validation)

Invalid transfers now return **HTTP 400 Bad Request** without using up a transfer number. A request is rejected when:

- The body, `FROM_LOC_ID`, `TO_LOC_ID`, or lines are missing.
- A location does not exist, or the From and To locations are the same.
- An item or unit is unknown, or the unit is not assigned to the item.
- A line or cell quantity is negative (zero is allowed).
- A serial number is unknown, not at the From location, or not available.

### `POST /Documents` (unknown values)

An unknown `USR_ID` or gift card code now returns **HTTP 400 Bad Request**, for example `Value does not exist: JSMITH (Parameter 'USR_ID')`.

### Sign-in for users with no password

Signing in as a user with no password now returns **HTTP 401 Unauthorized**. It previously returned **HTTP 400** with `Value cannot be null. (Parameter 's')`. Update any error handling that expects the 400.

### API log format

Log lines now include the user and a new device field. Update any tool that parses the log by position.

```text
time|event id|level|logger|user|company|device|message
```

Servers where one application pool serves several companies (for example, live and practice) now write one log file, named for the main company.

## New Endpoints

### `DELETE /Documents/Quotes`

Permanently removes an open quote.

**Highlights**

- Requires the `ticketNumber` query parameter. URL-encode numbers that contain spaces or slashes.
- Cannot be undone.
- Returns **HTTP 200 OK** on success.

**Example**

```http
DELETE /Documents/Quotes?ticketNumber=Q-10045
```

Response:

```json
{ "DOC_ID": 123456, "TKT_NO": "Q-10045" }
```

**Errors**

| Case | Status | `ERROR_DESCRIPTION` |
|---|---|---|
| Blank number | **400** | `A quote number is required. (Parameter 'ticketNumber')` |
| Unknown number | **404** (`ERROR_RECORD_NOT_FOUND`) | `Quote Q-10045 was not found.` |
| Not a quote | **400** | `Document Q-10045 is not a quote. (Parameter 'ticketNumber')` |
| Number shared by several quotes | **400** | `More than one quote has the number Q-10045. Nothing was removed. (Parameter 'ticketNumber')` |
| Quote has a payment | **400** | `Quote Q-10045 has a payment and cannot be voided. (Parameter 'ticketNumber')` |

## Endpoint Enhancements

### Device identification headers

You can now identify the calling device with four optional request headers. They work with both Bearer and Basic authentication.

**Supported headers**

- `X-Device-Id`
- `X-Device-Name`
- `X-Device-Serial`
- `X-Device-Imei`

**Highlights**

- Each value is kept to printable ASCII, with a maximum of 64 characters. Missing headers are skipped.
- Database writes set two SQL Server `SESSION_CONTEXT` keys that audit triggers can read: `RAPID_USER` (the signed-in user) and `RAPID_DEVICE`. Each is limited to 128 characters.
- The `SESSION_CONTEXT` keys require SQL Server 2016 or later. Older versions are otherwise unaffected.
- Audit triggers that read these keys are deployed separately.

**Example**

```http
GET /Documents?documentType=O HTTP/1.1
Authorization: Bearer <access token>
Company: <company alias>
X-Device-Id: c58e8ec12eea2f0f
X-Device-Name: Device_236
X-Device-Serial: 24136524700027
X-Device-Imei: 356466670266967
```

Resulting `RAPID_DEVICE` value:

```text
Device_236 [c58e8ec12eea2f0f] sn=24136524700027 imei=356466670266967
```

### `POST /TransferOut`

You can now pass the optional `workgroupId` query parameter to choose the workgroup used for the transfer number. Without it, the signed-in user's workgroup is used. Returns **HTTP 200 OK** on success.

**Example**

```http
POST /TransferOut?workgroupId=1 HTTP/1.1
Content-Type: application/json
```

```json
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

Response (trimmed):

```json
{ "XFER_NO": "100245", "BAT_ID": "BATCH1", "FROM_LOC_ID": "MAIN", "TO_LOC_ID": "STORE2" }
```

### `GET /Documents?documentType=O`

Order headers now include `_LOCK_STATUS_UNAVAILABLE`. When it is `true`, the lock check failed or took longer than 3 seconds, so treat `_IS_LOCKED` as unknown.

**Example**

```http
GET /Documents?documentType=O
```

Response (trimmed to the relevant fields):

```json
{
  "DOC_ID": 123456,
  "TKT_NO": "27-40021",
  "_IS_LOCKED": false,
  "_LOCK_STATUS_UNAVAILABLE": true
}
```

## Bug Fixes

### Open orders missing from the order list

`GET /Documents?documentType=O` built its pages from the oldest orders of any status, so many open orders never appeared. Pages now contain only open orders.

### Transfer out returned a serialization error

`POST /TransferOut` returned **HTTP 500**, and save failures never reached the caller. It now returns the saved transfer header, including the assigned `XFER_NO` and `BAT_ID`, or the actual error.

### Layaway save failures

Contact records kept the original document ID, which caused duplicate-key or missing-header errors when saving a layaway. They now save with the correct ID. Gift card and serial prompt records also carry the correct ID, for both orders and layaways.

### Order list failing or empty

A very large SQL Server lock table no longer causes **HTTP 500** on the order list. Locks from other company databases are now ignored.

### Order lock release affecting other sessions

Releasing a RapidGO order lock can no longer end a Counterpoint desktop session, or another company's session with the same ticket number.
