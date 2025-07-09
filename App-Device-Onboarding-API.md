
Device Onboarding endpoints for API usage.

## API Endpoint
All calls are made on the standard api endpoint:

    https://api-prod.maxloapi.com

## Check Device
Check if a device is already registered to an organization.

    POST /app/1/org/:org_id/device_check

#### Request Authentication

**app_secret_key** - _string_ - App secret key, provided in query string or body.

#### Request Path

**org_id** - _number_ - The organization ID.

#### Request Body

**machine_id** - _string_ - The machine ID of the device.

#### Responses

    200 OK

**device_id** - _number_ - The device ID.

**device_name** - _string_ - The device name.

**is_disabled** - _boolean_ - Is the device disabled.

**device_session_key** - _string_ - The device session key.

    404 Not Found

The device is not registered to this organization.

## Register Device
Register a new device to an organization.

    POST /app/1/org/:org_id/device_register

#### Request Authentication

**app_secret_key** - _string_ - provided in query string or body.

#### Request Path

**org_id** - _number_ - The organization ID.

#### Request Body

**machine_id** - _string_ - The machine ID of the device.

**device_name** - _string_ - The name of the device.

#### Responses

    200 OK

**device_session_key** - _string_ - The device session key.
