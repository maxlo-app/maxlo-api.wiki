
Device Multipart Upload endpoints for API usage.

## API Endpoint
All calls are made on the standard api endpoint:

    https://api-prod.maxloapi.com

## Start Multipart Upload
Initiates a multipart upload process, returning necessary information to upload file parts.

    POST /device/1/media_grant/:media_grant_id/multipart

#### Request Authentication

**device_session_key** - _string_ - provided in query string or body

#### Request Path

**media_grant_id** - _string_ - The media grant ID.

#### Request Body

**file_size** - _number_ - The total size of the file to be uploaded.

**file_hash** - _string_ - The hash of the file.

**part_list** - _array of object_ - An array of objects, each describing a part of the file.

  - **part_num** - _number_ - The part number.

  - **part_size** - _number_ - The size of the part.

  - **part_hash** - _string_ - The hash of the part.

#### Responses

    200 OK

**upload_id** - _string_ - The ID for the multipart upload.
**signed_url_list** - _array of object_ - An array of signed URLs for uploading each part.
  - **part_num** - _number_ - The part number.
  - **url** - _string_ - The signed URL for uploading the part.

    400 Bad Request

Missing or invalid parameters.

    409 Conflict

`skip_upload: true` - The file already exists and does not need to be uploaded.
`no_active_file: true` - No active file found for the given hash.

## Complete Multipart Upload
Finalizes a multipart upload after all parts have been uploaded.

    POST /device/1/media_grant/:media_grant_id/multipart_complete

#### Request Authentication

**device_session_key** - _string_ - provided in query string or body

#### Request Path

**media_grant_id** - _string_ - The media grant ID.

#### Request Body

**file_size** - _number_ - The total size of the file.

**file_hash** - _string_ - The hash of the file.

**s3_bucket_id** - _number_ - The ID of the S3 bucket where the object was uploaded.

**upload_id** - _string_ - The upload ID obtained from the `Start Multipart Upload` endpoint.

**part_list** - _array of object_ - An array of objects, each describing a part of the file.

  - **part_num** - _number_ - The part number.

  - **etag** - _string_ - The ETag of the uploaded part.

#### Responses

    201 Created

Multipart upload completed successfully.

    400 Bad Request

Missing or invalid parameters.

    404 Not Found

Upload ID not found.

    412 Precondition Failed

`not_finished` - Not all parts have been uploaded or the upload is not in a complete state.
