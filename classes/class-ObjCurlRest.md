`src/Curl/ObjCurlRest.php`

---

## ObjCurlRest
Every helper method (create, read, update, delete and patch) accepts an array of URI and query parameters.
This replaces placeholder in the specified path with its value. All leftovers are interpreted as query parameters. For example:

```php
$curl->path('/item/:item_id.json');
$curl->read(['item_id' => 1234, 'sort' => 'name']);
```

This resolves to `GET /item/1234.json?sort=name`.



#### Package
Application





### Overview

#### Public Properties
_No public properties found_
#### Constants
[DEFAULT_TIMEOUT()](#DEFAULT_TIMEOUT) | [FEATURES()](#FEATURES) | [MIN_CURL_VERSION()](#MIN_CURL_VERSION) | [USER_AGENT()](#USER_AGENT) | 
#### Public Methods
[__construct()](#__construct) | [accept()](#accept) | [basicAuth()](#basicAuth) | [certificate()](#certificate) | [ciphers()](#ciphers) | [contentType()](#contentType) | [cookie()](#cookie) | [cookies()](#cookies) | [create()](#create) | [delete()](#delete) | [fakeResponse()](#fakeResponse) | [features()](#features) | [form()](#form) | [fragment()](#fragment) | [get()](#get) | [head()](#head) | [header()](#header) | [headers()](#headers) | [host()](#host) | [insecure()](#insecure) | [json()](#json) | [mockResponse()](#mockResponse) | [multiform()](#multiform) | [params()](#params) | [patch()](#patch) | [path()](#path) | [payload()](#payload) | [port()](#port) | [post()](#post) | [privateKey()](#privateKey) | [put()](#put) | [queries()](#queries) | [query()](#query) | [read()](#read) | [referer()](#referer) | [reset()](#reset) | [secure()](#secure) | [sslopt()](#sslopt) | [timeout()](#timeout) | [update()](#update) | [url()](#url) | [user()](#user) | [version()](#version) | [xml()](#xml) | 

### Constants

#### DEFAULT_TIMEOUT
`DEFAULT_TIMEOUT = 30`
* Inherited from [\Curl\ObjCurl](class-ObjCurl)





#### FEATURES
`FEATURES = ['ipv6', 'kerberos4', 'ssl', 'libz']`
* Inherited from [\Curl\ObjCurl](class-ObjCurl)





#### MIN_CURL_VERSION
`MIN_CURL_VERSION = 0 + 0x10000 * 7 + 0x100 * 22 + 0x1 * 0`
* Inherited from [\Curl\ObjCurl](class-ObjCurl)





#### USER_AGENT
`USER_AGENT = 'PHP ObjCurl/1.0 (+https://github.com/zurborg/libcurl-objcurl-php)'`
* Inherited from [\Curl\ObjCurl](class-ObjCurl)









### Methods

#### __construct()

Instanciates a new object

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `__construct(string  $url = &#039;http://localhost/&#039;) : mixed`


#### accept()

Set Accept-header field

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `accept(string  $contentType) : self`


#### basicAuth()

Set HTTP basic authentication

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `basicAuth(string  $username, ?string  $password = null) : self`


#### certificate()

Set SSL client certificate

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `certificate(string  $file, string  $type = &#039;pem&#039;, ?string  $pass = null) : self`


#### ciphers()

Set SSL ciphers

> ```php
$objcurl->ciphers(['RSA+AES', 'ECDHE+AES'])
```
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `ciphers(string[]  $list) : self`


#### contentType()

Set Content-Type-header field

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `contentType(string  $contentType) : self`


#### cookie()

Set a single cookie

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `cookie(string  $key, string  $value) : self`


#### cookies()

Set multiple cookies at once

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `cookies(string[]  $cookies) : self`


**See also**
- [](classes/Curl-ObjCurl.html#method_cookie)
#### create()

Create a resource

> Performs a POST request
* Inherited from [\Curl\ObjCurlRest](class-ObjCurlRest)

`public` `create(string[]  $params = []) : \Curl\ObjCurl\Response`


#### delete()

Delete a resource

> Performs a DELETE request
* Inherited from [\Curl\ObjCurlRest](class-ObjCurlRest)

`public` `delete(string[]  $params = []) : \Curl\ObjCurl\Response`


#### fakeResponse()

Generate a fake response, bypassing response data directly

> This do not make an actual HTTP call and can be used in mock contexts
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `fakeResponse(int  $code = 200, array  $headers = [], string|null  $payload = null) : \Curl\ObjCurl\Response`


#### features()

Get a full list of supported cURL features

> The values in the array are either a version for example or just `true`.
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `features() : array`
`static` 

#### form()

Encode payload as application/x-www-form-urlencoded

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `form(string[]  $data) : self`


#### fragment()

Set path of URI

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `fragment(string  $fragment) : self`


#### get()

Submit request with GET method

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `get() : \Curl\ObjCurl\Response`


#### head()

Submit request with HEAD method

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `head() : \Curl\ObjCurl\Response`


#### header()

Set a single header field

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `header(string  $key, ?string  $value = null) : self`


#### headers()

Set multiple header fields

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `headers(string[]  $headers) : self`


**See also**
- [](classes/Curl-ObjCurl.html#method_header)
#### host()

Set host-part of URI

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `host(string  $host) : self`


#### insecure()

Do not use SSL

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `insecure() : self`


#### json()

Encode payload as JSON and set Accept- and Content-Type-headers accordingly

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `json(mixed  $data = null, string  $contentType = &#039;application/json&#039;) : self`


#### mockResponse()

Generate a fake response from scratch

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `mockResponse(string  $url, int  $code = 200, array  $headers = [], string|null  $payload = null) : \Curl\ObjCurl\Response`
`static` 

**See also**
- [](classes/Curl-ObjCurl.html#method_fakeResponse)
#### multiform()

Encode payload as multipart/form-data

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `multiform(string[]  $data) : self`


#### params()

Replace placeholders with values

> 
* Inherited from [\Curl\ObjCurlRest](class-ObjCurlRest)

`public` `params(string[]  $params) : self`


#### patch()

Update a resource

> Performs a PATCH request
* Inherited from [\Curl\ObjCurlRest](class-ObjCurlRest)

`public` `patch(string[]  $params = []) : \Curl\ObjCurl\Response`


#### path()

Set path of URI

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `path(string  $path) : self`


#### payload()

Set raw payload data

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `payload(array|object|string  $data) : self`


#### port()

Set port of URI

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `port(int  $port) : self`


#### post()

Submit request with POST method

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `post() : \Curl\ObjCurl\Response`


#### privateKey()

Set SSL private key

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `privateKey(string  $file, string  $type = &#039;pem&#039;, ?string  $pass = null) : self`


#### put()

Submit request with PUT method

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `put() : \Curl\ObjCurl\Response`


#### queries()

Set URL query param fields at once

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `queries(string[]  $params) : self`


#### query()

Set URL query param field

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `query(string  $key, ?string  $value = null) : self`


#### read()

Read a resource

> Performs a GET request
* Inherited from [\Curl\ObjCurlRest](class-ObjCurlRest)

`public` `read(string[]  $params = []) : \Curl\ObjCurl\Response`


#### referer()

Set referer

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `referer(string  $referer) : self`


#### reset()

Reset every cURL-specific option except URL

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `reset() : self`


#### secure()

Use SSL (HTTPS)

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `secure() : self`


#### sslopt()

Set a SSL option

> Recognized boolean options:
+ `falsestart`
+ `enable_alpn`
+ `enable_npn`
+ `verifypeer`
+ `verifystatus`

Integer options:
+ `verifyhost`

String options:
+ `cipher_list` (but see also `ciphers` method below)
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `sslopt(string  $key, mixed  $val) : self`


#### timeout()

Set timeout in seconds

> If supported by cURL, fractional seconds are allowed. Otherwise the value will be truncated and interpreted as an integer
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `timeout(float  $seconds) : self`


#### update()

Replace a resource

> Performs a PUT request
* Inherited from [\Curl\ObjCurlRest](class-ObjCurlRest)

`public` `update(string[]  $params = []) : \Curl\ObjCurl\Response`


#### url()

Set URL

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `url(string  $url) : self`


#### user()

Set user-part of URI

> This is the @user part before the hostname of an URI
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `user(string  $user) : self`


#### version()

Get some information about cURL

> ```php
$curl_version = ObjCurl::version();
```
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `version(string  $param = &#039;version&#039;, mixed  $default = null) : mixed`
`static` 

#### xml()

Encode paylod as XML and set Accept- and Content-Type-headers accordingly

> 
* Inherited from [\Curl\ObjCurl](class-ObjCurl)

`public` `xml(?\DOMDocument  $doc = null, string  $contentType = &#039;application/xml&#039;) : self`







***
[\\](Home) » Classes » ObjCurlRest