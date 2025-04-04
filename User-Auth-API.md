Authentication endpoints for API usage.

## API Endpoint
All calls are made on the standard api endpoint:

    https://api-prod.maxloapi.com

## Get Login Code
Retrieve a code to trade for a user_session_key for future communication
with the API. Will generate an email to the specified address to
authenticate the user. The email will contain a verification code that
should be entered to receieve a user_ession_key for access to the API.

    POST /api/1/email_code

#### Request Authentication

None

#### Request Arguments

**email** - _string_ - Email address of user to authenticate

#### Responses

    200 OK

## Get Login Code
Retrieve a code to trade for a user_session_key for future communication
with the API. Will generate an email to the specified address to
authenticate the user. The email will contain a verification code that
should be entered to receieve a user_ession_key for access to the API.

    POST /api/1/email_login

#### Request Authentication

None

#### Request Arguments

**email** - _string_ - Email address of user to authenticate

**login_code** - _string_ - Login code recieved by the user over email

#### Responses

    200 OK

**user_session_key** - _string_ - Authentication key for the session

**user** - _object_ - User object containing user_id, email, user_name

## Logout
Disable the current session.

    POST /api/1/user/logout

#### Request Authentication

**user_session_key** - _string_ - provided in query string or body

#### Request Arguments

None

#### Responses

    200 OK

Successfully disabled the session_key.

## User Information
Get information about the logged in user.

    GET /api/1/user/current

#### Request Authentication

**user_session_key** - _string_ - provided in query string or body

#### Request Arguments

None

#### Responses

    200 OK

**user_id** - _number_ - User ID

**email** - _string_ - User email address

**user_name** - _string_ - User display name

**org_list** - _list of objects_ - List of organizations this user belongs to

- **org_id** - _number_ - Organization ID

- **org_name** - _string_ - Organization name

<!-- -->
    403 Forbidden

Not logged in

