## Keystone v3 API
 
As Keyrock backend is based on Openstack Keystone, it fully implement its APIs. You can check them [here](http://developer.openstack.org/api-ref-identity-v3.html). Openstack also provides some [curl examples](http://docs.openstack.org/developer/keystone/api_curl_examples.html) in order to understand how the API works.

In order to manage other entities that only Keyrock offers, you have to use the extensions APIs, explained bellow. This APIs are exposed by the back-end NOT the front-end.

## Consumers API

Consumer CRUD

| Methods       | URL                                      |
| ------------- |:----------------------------------------:|
| INDEX         | GET /OS-OAUTH2/consumers                 |
| CREATE        | POST /OS-OAUTH2/consumers                |
| READ          | GET /OS-OAUTH2/consumers/$consumer_id    |
| UPDATE        | PATCH /OS-OAUTH2/consumers/$consumer_id  |
| DELETE        | DELETE /OS-OAUTH2/consumers/$consumer_id |


## Roles API

Coming soon... 
