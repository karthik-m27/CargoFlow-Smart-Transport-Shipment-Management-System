# CargoFlow API Documentation

> API reference based on the route declarations and view/serializer code
> in the supplied `Transport.zip`. This documents the routes and
> declared permissions visible in that source snapshot; it does not
> imply that every endpoint has been manually exercised.

## Base URL

Local Django development server:

`http://127.0.0.1:8000`

All API routes below are relative to this base URL.

## Authentication

CargoFlow uses Django REST Framework with Simple JWT. For protected
endpoints, send the access token in the HTTP Authorization header:

``` http
Authorization: Bearer <access_token>
```

### Register

`POST /api/accounts/register/`

Request body:

``` json
{
  "phone_number": "+91XXXXXXXXXX",
  "email": "user@example.com",
  "password": "use-a-strong-password",
  "confirm_password": "use-a-strong-password"
}
```

Provide at least one contact field (phone number or email). Password
must be at least 8 characters and pass Django password validation. The
confirmation must match. Phone/email are optional individually, but at
least one is required.

Success (`201 Created`) returns a message and user id, phone number, and
email. Password fields are write-only.

### Login

`POST /api/accounts/login/`

Request body:

``` json
{
  "identifier": "phone-number-or-email",
  "password": "your-password"
}
```

On success (`200 OK`), response contains user details and
`tokens.access` and `tokens.refresh`. Invalid credentials return
serializer validation errors (`400 Bad Request`).

### Refresh access token

`POST /api/accounts/token/refresh/`

Simple JWT's `TokenRefreshView` is registered at this route. Submit the
refresh token according to Simple JWT's token-refresh request format.
The project's configured token lifetimes are 15 minutes for access and 1
day for refresh.

### Get profile

`GET /api/accounts/profile/`

Requires authentication. Returns the authenticated user's id, phone
number, and email.

### Logout

`POST /api/accounts/logout/`

Requires authentication.

Request body:

``` json
{
  "refresh": "<refresh_token>"
}
```

The view checks that the refresh token belongs to the authenticated user
and blacklists it. Missing refresh token returns `400`; a token
belonging to another user returns `403`; invalid/expired token returns
`400`.

## Endpoint Catalog

Permission notation: - **Authenticated**: view declares
`IsAuthenticated`. - **Authenticated + Staff**: view declares both
`IsAuthenticated` and `IsAdminUser`. - **Not declared in view**: the
view has no explicit `permission_classes`; effective permissions are
determined by DRF defaults/settings and should be confirmed for runtime.

### Accounts

  --------------------------------------------------------------------------------
  Method                  Endpoint                         Declared permission
  ----------------------- -------------------------------- -----------------------
  POST                    `/api/accounts/register/`        Not declared in view

  POST                    `/api/accounts/login/`           Not declared in view

  POST                    `/api/accounts/token/refresh/`   Simple JWT view; verify
                                                           runtime defaults

  GET                     `/api/accounts/profile/`         Authenticated

  POST                    `/api/accounts/logout/`          Authenticated
  --------------------------------------------------------------------------------

### Businesses

  ----------------------------------------------------------------------------------
  Method                  Endpoint                           Declared permission
  ----------------------- ---------------------------------- -----------------------
  POST                    `/api/businesses/create/`          Authenticated

  GET                     `/api/businesses/list/`            Authenticated

  GET, PUT, PATCH, DELETE `/api/businesses/<business_id>/`   Authenticated

  GET                     `/api/businesses/directory/`       Authenticated
  ----------------------------------------------------------------------------------

`business_id` is a UUID path parameter.

### Vehicles

  -------------------------------------------------------------------------------
  Method                  Endpoint                        Declared permission
  ----------------------- ------------------------------- -----------------------
  POST                    `/api/vehicles/create/`         Authenticated

  GET                     `/api/vehicles/list/`           Authenticated

  GET, PUT, PATCH, DELETE `/api/vehicles/<vehicle_id>/`   Authenticated
  -------------------------------------------------------------------------------

`vehicle_id` is a UUID path parameter.

### Drivers

  -------------------------------------------------------------------------------------------------------------------
  Method                  Endpoint                                                            Declared permission
  ----------------------- ------------------------------------------------------------------- -----------------------
  GET, POST, PATCH        `/api/drivers/profile/`                                             Authenticated

  GET, POST               `/api/drivers/documents/`                                           Authenticated

  PATCH                   `/api/drivers/documents/<document_id>/verify/`                      Authenticated + Staff

  GET                     `/api/drivers/documents/<document_id>/download/`                    Authenticated

  GET, POST               `/api/drivers/business-associations/`                               Authenticated

  PATCH                   `/api/drivers/business-associations/<association_id>/approve/`      Authenticated

  PATCH                   `/api/drivers/business-associations/<association_id>/deactivate/`   Authenticated
  -------------------------------------------------------------------------------------------------------------------

UUID path parameters are used for `document_id` and `association_id`.
The association approve/deactivate views declare authentication;
role/ownership rules may also be enforced in view logic and should be
reviewed before relying on the table alone.

### Trips

  Method       Endpoint                         Declared permission
  ------------ -------------------------------- ---------------------
  GET, POST    `/api/trips/`                    Authenticated
  GET, PATCH   `/api/trips/<trip_id>/`          Authenticated
  POST         `/api/trips/<trip_id>/assign/`   Authenticated
  POST         `/api/trips/<trip_id>/status/`   Authenticated

`trip_id` is a UUID path parameter.

### Expenses

  Method      Endpoint                                       Declared permission
  ----------- ---------------------------------------------- ---------------------
  GET, POST   `/api/expenses/`                               Authenticated
  POST        `/api/expenses/create/`                        Authenticated
  POST        `/api/expenses/driver-submit/`                 Authenticated
  POST        `/api/expenses/<expense_id>/approve/`          Authenticated
  POST        `/api/expenses/<expense_id>/reject/`           Authenticated
  GET         `/api/expenses/<expense_id>/receipt/`          Authenticated
  POST        `/api/expenses/<expense_id>/withdraw/`         Authenticated
  POST        `/api/expenses/<expense_id>/cancel/`           Authenticated
  POST        `/api/expenses/<expense_id>/reimbursements/`   Authenticated

`expense_id` is a UUID path parameter.

### Financials

  ---------------------------------------------------------------------------------------------------------------------
  Method                  Endpoint                                                              Declared permission
  ----------------------- --------------------------------------------------------------------- -----------------------
  POST                    `/api/financials/trips/<trip_id>/payments/`                           Authenticated

  POST                    `/api/financials/payments/<payment_id>/refunds/`                      Authenticated

  POST                    `/api/financials/driver-payments/<driver_payment_id>/transactions/`   Authenticated

  GET                     `/api/financials/driver-payments/<driver_payment_id>/summary/`        Authenticated

  POST                    `/api/financials/settlements/`                                        Authenticated

  POST                    `/api/financials/trips/<trip_id>/rent-adjustments/`                   Authenticated

  POST                    `/api/financials/commissions/<commission_id>/adjustments/`            Authenticated

  GET                     `/api/financials/trips/<trip_id>/summary/`                            Authenticated
  ---------------------------------------------------------------------------------------------------------------------

All ID path parameters above are UUIDs.

### Dashboard and reports

  Method   Endpoint                               Declared permission
  -------- -------------------------------------- ---------------------
  GET      `/api/dashboard/summary/`              Authenticated
  GET      `/api/dashboard/monthly-report/`       Authenticated
  GET      `/api/dashboard/recent-trips/`         Authenticated
  GET      `/api/dashboard/trip-income/`          Authenticated
  GET      `/api/dashboard/monthly-report/pdf/`   Authenticated
  GET      `/api/dashboard/driver/`               Authenticated

## Access-Control Notes

`IsAuthenticated` establishes that a caller is logged in; by itself it
does not guarantee that the caller can access only their own records.
The views should also scope object queries by the current user's role,
business relationship, or ownership.

The driver document verification view explicitly declares `IsAdminUser`
in addition to `IsAuthenticated`. Other role and object-ownership rules
may be implemented within view logic; consult those view implementations
when changing permissions.

## Example: Call a protected API

``` http
GET /api/accounts/profile/ HTTP/1.1
Host: 127.0.0.1:8000
Authorization: Bearer <access_token>
```

## HTTP Status Codes

Common statuses used or expected by the API include:

-   `200 OK` --- successful request
-   `201 Created` --- resource created (registration explicitly returns
    this)
-   `400 Bad Request` --- validation error or invalid/missing token
    input
-   `403 Forbidden` --- authenticated caller is not permitted for the
    specific operation (logout explicitly uses this for a refresh token
    belonging to another user)
-   `401 Unauthorized` --- missing/invalid authentication for protected
    endpoints

Exact response schemas for non-authentication endpoints depend on their
serializers and view implementations; add request/response examples
after those schemas are reviewed and endpoints are tested.
