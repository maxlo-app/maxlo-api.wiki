
Device Download endpoints for API usage.

## API Endpoint
All calls are made on the standard api endpoint:

    https://api-prod.maxloapi.com

## Check Download List
Check a list of hashes to see if they are available for download.

    POST /device/1/media_grant/:media_grant_id/download

#### Request Authentication

**device_session_key** - _string_ - provided in query string or body

#### Request Path

**media_grant_id** - _string_ - The media grant ID.

#### Request Body

**hash_list** - _array of string_ - Array of hashes to check.

#### Responses

    200 OK

**download_list** - _array of object_ - Array of download information.

- **file_hash** - _string_ - The hash of the file.

- **file_size** - _number_ - The size of the file.

- **chunk_size** - _number_ - The chunk size of the file.

- **url** - _string_ - The URL to download the file from.

- **is_deleted** - _boolean_ - Is the file deleted.
