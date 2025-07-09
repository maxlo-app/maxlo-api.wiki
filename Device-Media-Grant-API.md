
Device Media Grant endpoints for API usage.

## API Endpoint
All calls are made on the standard api endpoint:

    https://api-prod.maxloapi.com

## Get Mounts
Get a list of media grants for the device.

    POST /device/1/media_grant

#### Request Authentication

**device_session_key** - _string_ - provided in query string or body

#### Request Body

**version** - _string_ - (optional) The version of the device client.

#### Responses

    200 OK

**is_device_disabled** - _boolean_ - Is the device disabled.

**media_grant_list** - _array of object_ - Array of media grants.

- **media_grant_id** - _string_ - The media grant ID.

- **grant_name** - _string_ - The name of the media grant.

- **volume_id** - _number_ - The volume ID.

- **prefix_path** - _string_ - The prefix path for the media grant.

- **is_disabled** - _boolean_ - Is the media grant disabled.

- **volume_encryption_key** - _string_ - The volume encryption key.

    404 Not Found

The device was not found.
