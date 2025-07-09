
Device Upload endpoints for API usage.

## API Endpoint
All calls are made on the standard api endpoint:

    https://api-prod.maxloapi.com

## Post Upload
Get upload parameters for a list of files.

    POST /device/1/media_grant/:media_grant_id/upload

#### Request Authentication

**device_session_key** - _string_ - provided in query string or body

#### Request Path

**media_grant_id** - _string_ - The media grant ID.

#### Request Body

**file_list** - _array of object_ - Array of files to upload.

- **file_hash** - _string_ - The hash of the file.

- **file_size** - _number_ - The size of the file.

#### Responses

    200 OK

**upload_list** - _array of object_ - Array of upload information.

- **file_hash** - _string_ - The hash of the file.

- **file_size** - _number_ - The size of the file.

- **skip_upload** - _boolean_ - (optional) The file is already uploaded or not required.

- **signed_opts** - _object_ - (optional) Signed options to upload the file.

  - **host** - _string_ - Host for the upload

  - **method** - _string_ - Method for the upload

  - **path** - _string_ - Path for the upload

  - **url** - _string_ - Complete url for the upload

  - **headers** - _object_ - Key value object of headers to include in the upload.

- **s3_bucket_id** - _number_ - (optional) Bucket ID for the upload.

**upload_disabled** - _boolean_ - (optional) Uploads to this bucket are disabled by policy.  `upload_list` will be empty if this is true.

## Post S3 Object
Registers an S3 object with the system. This is typically called after a file has been successfully uploaded to S3.

    POST /device/1/media_grant/:media_grant_id/s3_object

#### Request Authentication

**device_session_key** - _string_ - provided in query string or body

#### Request Path

**media_grant_id** - _string_ - The media grant ID.

#### Request Body

**s3_bucket_id** - _number_ - The ID of the S3 bucket where the object was uploaded.
**file_hash** - _string_ - The hash of the file.
**file_size** - _number_ - The size of the file.

#### Responses

    200 OK

Object registered successfully.

    400 Bad Request

Missing or invalid parameters.
