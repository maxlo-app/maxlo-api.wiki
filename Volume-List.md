Media Directory endpoints for API usage.

## API Endpoint
All calls are made on the standard api endpoint:

    https://api-prod.maxloapi.com

## Get the volume list
Retreieve a list of volumes that you have access to in the specified org
given your authentication key.  `volume_id` is a  stable identifiers but
`volume_name` is not.

    GET /api/1/org/<org_id>/volume

#### Request Authentication

**user_session_key** - _string_ - provided in query string or body

#### Request Path

**org_id** - _number_ - An org the user has permissions in.

#### Responses

    200 OK

**volume_list** - _list of objects_ - List of volumes

- **volume_id** - _number_ - Volume ID

- **volume_name** - _string_ - Volume name

- **min_expire_size** - _number_ - Minimium object size to qualify for expiry.

- **live_expire_days** - _number_ - Number of days the backend will keep live data in cloud stores.

- **dead_expire_days** - _number_ - Number of days the backend will keep deleted and non-current version data in cloud stores.

- **is_disabled** - _number_ - 1 if the volume is disabled.

- **is_user_volume** - _number_ - 1 if the volume is disabled.

<!-- -->
    403 Forbidden

Not logged in

