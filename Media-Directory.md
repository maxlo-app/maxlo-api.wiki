Media Directory endpoints for API usage.

## API Endpoint
All calls are made on the standard api endpoint:

    https://api-prod.maxloapi.com

## Find media by single path
Retrieve the `media_id` and other data for a specific path in the volume.
The `media_id` is stable for a priticular path forever.  Deleting or modifying
the file does not change it's `media_id`.

    GET /api/1/media/find

#### Request Authentication

**user_session_key** - _string_ - provided in query string or body

#### Request Arguments

**volume_id** - _number_ - Volume to search

**media_path** - _string_ - Path to search for media.  Case-insensitive.

#### Responses

    200 OK

**media_id** - _number_ - Media ID

**media_path** - _string_ - The path for the file.

**file_hash** - _string_ - The hash of the file.

**file_size** - _number_ - The size of the file.

**ctime** - _string_ - The ISO8601 string of the ctime of the file.

**mtime** - _string_ - The ISO8601 string of the ctime of the file.

**last_update_user_id** - _number_ - The ID of the last user to modify the file, may be null if the last update was a device.

**last_update_device_id** - _number_ - The ID of the last user to modify the file, may be null if the last update was a user.

**last_updated** - _string_ - The ISO8601 string of the last update of the file.

**is_deleted** - _number_ - 1 if the file is deleted.

<!-- -->
    403 Forbidden

Not logged in

<!-- -->
    404 Not Found

No media object at that path.

## Request directory listing
Retreieve the files and directories at a particular path.

    GET /api/1/media/dir

#### Request Authentication

**user_session_key** - _string_ - provided in query string or body

#### Request Arguments

**volume_id** - _number_ - Volume to search

**prefix_path** - _string_ - Prefix to search for media.  (Case insenstive)

#### Responses

    200 OK

**media_list** - _list of object_ - List of files with that `prefix_path`.

- **media_id** - _number_ - Media ID

- **media_path** - _string_ - The path for the file.

- **file_hash** - _string_ - The hash of the file.

- **file_size** - _number_ - The size of the file.

- **ctime** - _string_ - The ISO8601 string of the ctime of the file.

- **mtime** - _string_ - The ISO8601 string of the ctime of the file.

- **last_update_user_id** - _number_ - The ID of the last user to modify the file, may be null if the last update was a device.

- **last_update_device_id** - _number_ - The ID of the last user to modify the file, may be null if the last update was a user.

- **last_updated** - _string_ - The ISO8601 string of the last update of the file.

- **is_deleted** - _number_ - 1 if the file is deleted.

**dir_list** - _list of object_ - List of sub-directoriess with that `prefix_path`

- **dir_name** - _string_ - Complete subdirectory path.

- **file_count** - _number_ - Number of live files in that subdirectory and all further subdirectories.  0 indicated the sudirectory tree only contains deleted files.

<!-- -->
    403 Forbidden

Not logged in

## Media file details
Retreieve the details of a particular file.

    GET /api/1/media/<media_id>

#### Request Authentication

**user_session_key** - _string_ - provided in query string or body

#### Request Path

**media_id** - _number_ - Media ID for the file.

#### Request Arguments

**volume_id** - _number_ - Volume containing the media object.

#### Responses

    200 OK

**media_id** - _number_ - Media ID

**media_path** - _string_ - The path for the file.

**file_hash** - _string_ - The hash of the file.

**file_size** - _number_ - The size of the file.

**ctime** - _string_ - The ISO8601 string of the ctime of the file.

**mtime** - _string_ - The ISO8601 string of the ctime of the file.

**last_update_user_id** - _number_ - The ID of the last user to modify the file, may be null if the last update was a device.

**last_update_device_id** - _number_ - The ID of the last user to modify the file, may be null if the last update was a user.

**last_updated** - _string_ - The ISO8601 string of the last update of the file.

**is_deleted** - _number_ - 1 if the file is deleted.

<!-- -->
    403 Forbidden

Not logged in

<!-- -->
    404 Not Found

No media object with that ID.
