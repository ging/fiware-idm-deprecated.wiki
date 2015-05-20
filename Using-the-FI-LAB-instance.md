There is already a deployed instance of the FI-LAB IdM available at https://account.lab.fi-ware.org/

## Register your user account

In order to start using the FI-WARE IdM, [you must first register your own account](https://account.lab.fi-ware.org/users/sign_up).

## Register your application

The next step is [registering you own application](https://account.lab.fi-ware.org/site/clients/new). The `Callback URL` attribute is a mandatory parameter used in OAuth2 authentication. The IdM provides you with a `Client ID` and a `Client Secret` which are used in OAuth2

## OAuth2 Authentication

The FI-WARE IdM complies with the OAuth2 standard described in [RFC 6749](http://tools.ietf.org/html/rfc6749). The common authentication steps are retrieving an access code and exchanging that access code for a real token

### Get Access Code Request

```http
GET /oauth2/authorize?response_type=code&client_id=1&state=xyz
&redirect_uri=https%3A%2F%2Fclient%2Eexample%2Ecom%2Fcallback_url HTTP/1.1
Host: account.lab.fi-ware.org
```

The `response_type` attribute is mandatory and must be set to `code`. The `client_id` attribute is the one provided by the FI-WARE IdM upon application registration. The `redirect_uri` attribute must match the `Callback URL` attribute provided to the IdM within the application registration.

```http
HTTP/1.1 302 Found
Location: https://client.example.com/callback_url?code=SplxlOBeZQQYbYS6WxSbIA&state=xyz
```

### Get Access Token Request

```http
POST /oauth2/token HTTP/1.1
Host: account.lab.fi-ware.org
Authorization: Basic czZCaGRSa3F0MzpnWDFmQmF0M2JW
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=SplxlOBeZQQYbYS6WxSbIA
&redirect_uri=https%3A%2F%2Fclient%2Eexample%2Ecom%2Fcallback_url
```

The `Authorization Basic` header is built with the `Client ID` and `Client Secret` credentials provided by the FI-WARE IdM following the [standard](http://tools.ietf.org/html/rfc2617). So the string will be 

```
base64(client_id:client_secret)
```

The `redirect_uri` parameter must match the `Callback URL` attribute provided in the application registration.

```http
HTTP/1.1 200 OK
Content-Type: application/json;charset=UTF-8
Cache-Control: no-store
Pragma: no-cache

{
    "access_token":"2YotnFZFEjr1zCsicMWpAA",
    "token_type":"bearer",
    "expires_in":3600,
    "refresh_token":"tGzv3JOkF0XG5Qx2TlKWIA",
}
```

## Get user information and roles

```
GET /user?access_token=2YotnFZFEjr1zCsicMWpAA
```

```
{
  schemas: ["urn:scim:schemas:core:2.0:User"],
  id: 1,
  actorId: 1,
  nickName: "demo",
  displayName: "Demo user",
  email: "demo@fi-ware.org",
  roles: [
    {
      id: 1,
      name: "Manager"
    },
    {
      id: 7
      name: "Ticket manager"
    }
  ],
  organizations: [
    {
       id: 1,
       actorId: 2,
       displayName: "Universidad Politecnica de Madrid",
       roles: [
         {
           id: 14,
           name: "Admin"
         }
      ]
    }
  ]
}
```