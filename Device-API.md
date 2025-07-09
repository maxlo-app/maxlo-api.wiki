
Device endpoints for API usage.

## API Endpoint
All calls are made on the standard api endpoint:

    https://api-prod.maxloapi.com/

## Get Current Device
Get information about the current device.

    POST /device/1/current

#### Request Authentication

**device_session_key** - _string_ - provided in query string or body

#### Responses

    200 OK

**device_id** - _number_ - The device ID.

**device_name** - _string_ - The device name.

**user_id** - _number_ - The user ID of the device owner.

**user_name** - _string_ - The user name of the device owner.

**upload_priority** - _number_ - The upload priority for the device.

**is_disabled** - _boolean_ - Is the device disabled.

**is_upload_disabled** - _boolean_ - Is upload disabled for the device.

**is_download_disabled** - _boolean_ - Is download disabled for the device.

    403 Forbidden

Invalid device session key.

    412 Precondition Failed

The device is disabled.
