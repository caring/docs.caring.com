# Lead Statuses

A Lead Status tells us how a lead we sent you is progressing. Send one each time the lead moves forward in your CRM, for example when a tour is scheduled or the person moves in. Use the [Allowed Status and Sub-Status](#allowed-status-and-sub-status) table below to map your CRM statuses on to Caring.com statuses.

## Creating a Lead Status

### HTTP Request

`POST https://dir.caring.com/api/v2/lead-status.json`

Sandbox: For testing lead statuses, use our staging environment: `POST https://stag-dir.caring.com/api/v2/lead-status.json`

```shell
curl "https://dir.caring.com/api/v2/lead-status.json" \
  -H "Caring-Partner: TOKEN_VALUE" \
  -H "Content-Type: application/json" \
  -d '{
        "lead_id": "1234",
        "status": "valid_lead",
        "sub_status": "timeframe_30",
        "notes": "After speaking with the customer, they will likely be moving within 30 days."
    }'
```

Set the `Content-Type` header to match the body: `application/json` for JSON, or `application/x-www-form-urlencoded` for form data.

### Request Attributes

Parameter | Type | Required | Description
--------- | ---- | -------- | -----------
lead_id | String | Yes, unless `affiliate_lead_id` is sent | The id of the lead, as sent to you by Caring.com. Send it as a string, for example `"1234"`.
affiliate_lead_id | String | Yes, unless `lead_id` is sent | The id of the lead in your own system, if it was given to Caring.com when the lead was created. If you send both ids, `affiliate_lead_id` is tried first. Normally, prefer `lead_id`.
status | String | Yes | One of the allowed lead statuses, in lower case. [See Allowed Statuses](#allowed-status-and-sub-status)
sub_status | String | Depends on status | A more granular reason for the lead status. Leave it out for statuses that have no sub-status. Do not send `"N/A"`. [See Allowed Statuses](#allowed-status-and-sub-status)
tour_time | DateTime String | No | The tour's time and date: a 24-hour time and a `MM/DD/YYYY` date separated by a space. Ex: `07:00 01/31/2019`, `13:00 12/25/2019`. A value in any other format is rejected and the status is not saved.
notes | String | No | Extra information about the lead. Limit 2,000 characters.

> A successful response will respond with an `HTTP 200 OK` and echo back the attributes we accepted:

```json
{
    "lead_id": "1234",
    "status": "valid_lead",
    "sub_status": "timeframe_30",
    "notes": "After speaking with the customer, they will likely be moving within 30 days."
}
```

> Validation errors respond with an `HTTP 400` and JSON like this:

```json
{
    "error_code": 400,
    "error_message": "Validation Failed",
    "errors": [
        {
            "field": "lead_id",
            "message": "lead_id either a lead id or an affiliate lead id is required"
        }
    ]
}
```

> Some errors use a second shape, with `statusCode`, `message` and `error`. `message` may be a string or an array of strings. For example, when `lead_id` is sent as a decimal number such as `1234.5`:

```json
{
    "statusCode": 400,
    "message": ["lead_id must be a string"],
    "error": "Bad Request"
}
```

### Allowed Status and Sub-Status

The following `status` and `sub_status` pairs can be sent. Where the sub-status is "(none)", leave `sub_status` out of the request.

Status | Sub Status
------ | ----------
valid_lead | timeframe_30
valid_lead | timeframe_90
valid_lead | timeframe_gt_90
owner_changed | (none)
tour_scheduled | (none)
tour_scheduled | virtual
tour_scheduled | in_person
tour_rescheduling | (none)
tour_rescheduling | virtual
tour_rescheduling | in_person
tour_confirmed | (none)
tour_confirmed | virtual
tour_confirmed | in_person
tour_completed | (none)
tour_completed | virtual
tour_completed | in_person
wait_list | (none)
move_in_commitment | (none)
moved_in | (none)
moved_in | resident
moved_in | respite
community_not_appropriate | (none)
not_qualified | too_young
closed | required_care_unavailable
closed | too_much_care
closed | too_independent
closed | too_young
closed | budget_too_low
closed | received_lead_previously
closed | deceased
invalid_lead | unable_to_contact
invalid_lead | bad_contact_information
invalid_lead | deceased
invalid_lead | vendor

### HTTP Response Statuses

Status | Description
--------- | -----------
200 | Success
400 | Validation Failed
401 | Unauthorized
403 | Forbidden
404 | Lead Not Found
500 | Internal Server Error
