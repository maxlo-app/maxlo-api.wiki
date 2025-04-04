Media Upload endpoints for API usage.

## API Endpoint
All calls are made on the standard api endpoint:

    https://api-prod.maxloapi.com

## Get a list of upload parameters for media files.
Take a list of hashes and get upload parameters for those files.

    POST /api/1/volume/<volume_id>/upload

#### Request Authentication

**user_session_key** - _string_ - provided in query string or body

#### Request Path

**volume_id** - _number_ - Volume to upload file hash for.

#### Request Body

**file_list** - _array of object_ - Array of files to upload

- **file_hash** - _string_ - The hash of the file.

- **file_size** - _number_ - The size of the file.

#### Responses

    200 OK

**upload_list** - _array of object_ - Array of results.

- **file_hash** - _string_ - The hash of the file.

- **file_size** - _number_ - The size of the file.

- **skip_upload** - _boolean_ - (optional) The file is already uploaded or not required.

- **no_active_file** - _boolean_ - (optional) The file is not needed by any
active media file in that volume.

- **signed_opts** - _object_ - (optional) Signed options to upload the file.

  - **host** - _string_ - Host for the upload

  - **method** - _string_ - Method for the upload

  - **path** - _string_ - Path for the upload

  - **host** - _string_ - Host for the upload

  - **url** - _string_ - Complete url for the upload

  - **headers** - _object_ - Key value object of headers to include in the
upload.

- **s3_bucket_id** - _number_ - (optional) Bucket ID for the upload.

**upload_disabled** - _boolean_ - (optional) Uploads to this bucket are
disabled by policy.  `upload_list` will be empty if this is true.

<!-- -->
    403 Forbidden

Not logged in

## Confirm an object upload
Confirm an upload is complete for a single s3 object.

    POST /api/1/volume/<volume_id>/s3_object

#### Request Authentication

**user_session_key** - _string_ - provided in query string or body

#### Request Path

**volume_id** - _number_ - Volume to upload file hash for.

#### Request Body

**s3_bucket_id** - _number_ - The `s3_bucket_id` from the upload list.

**file_hash** - _string_ - The hash of the file.

**file_size** - _number_ - The size of the file.

#### Responses

    200 OK

Success

<!-- -->
    403 Forbidden

Not logged in

## Create or resume a multipart upload
Create or resume a multipart upload for an object.  You should use this
endpoint before each part upload to verify the part is needed.  It is highly
advised you randomize part upload order to parallelize correctly with other
clients.  See [File Hashing](wiki/File-Hashing) for details on creating the
parts list correctly.

    POST /api/1/volume/<volume_id>/multipart

#### Request Authentication

**user_session_key** - _string_ - provided in query string or body

#### Request Path

**volume_id** - _number_ - Volume to upload file hash for.

#### Request Body

**file_hash** - _string_ - The hash of the file.

**file_size** - _number_ - The size of the file.

**part_list** - _array of object_ - Array of parts for the upload

- **part_hash** - _string_ - The hash of the part.

- **part_size** - _number_ - The size of the part.

#### Responses

    200 OK

Success

**skip_upload** - _boolean_ - (optional) Skip upload.

**no_active_file** - _boolean_ - (optional) No active media file with that
`file_hash`.

**s3_bucket_id** - _number_ - Bucket ID for the upload.

**upload_id** - _string_ - Upload ID for the upload.

**upload_list** - _array of object_ - Array of results.

- **part_hash** - _string_ - The hash of the file.

- **part_size** - _number_ - The size of the file.

- **signed_opts** - _object_ - (optional) Signed options to upload the file.

  - **host** - _string_ - Host for the upload

  - **method** - _string_ - Method for the upload

  - **path** - _string_ - Path for the upload

  - **host** - _string_ - Host for the upload

  - **url** - _string_ - Complete url for the upload

  - **headers** - _object_ - Key value object of headers to include in the
upload.

<!-- -->
    403 Forbidden

Not logged in

## Complete a multipart upload
Complete a multipart upload for an object.

    POST /api/1/volume/<volume_id>/multipart_complete

#### Request Authentication

**user_session_key** - _string_ - provided in query string or body

#### Request Path

**volume_id** - _number_ - Volume to upload file hash for.

#### Request Body

**file_hash** - _string_ - The hash of the file.

**file_size** - _number_ - The size of the file.

**s3_bucket_id** - _number_ - The `s3_bucket_id` from the upload list.

**upload_id** - _string_ - The upload ID for the upload.

**part_list** - _array of object_ - Array of parts for the upload

- **part_hash** - _string_ - The hash of the part.

- **part_size** - _number_ - The size of the part.

#### Responses

    201 Created

Completed the upload and the file is available for download.

<!-- -->
    200 OK

Success.  The upload was already complete.

<!-- -->
    404 Not Found

The upload was not found for the specified parameters.
