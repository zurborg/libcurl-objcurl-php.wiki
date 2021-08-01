`src/Curl/ObjCurl/Response.php`

---

## Response




#### Package
Application





### Overview

#### Public Properties
_No public properties found_
#### Constants
_No constants found_
#### Public Methods
[__toString()](#__toString) | [complain()](#complain) | [contentType()](#contentType) | [cookie()](#cookie) | [cookies()](#cookies) | [decode()](#decode) | [decodeJSON()](#decodeJSON) | [decodeXML()](#decodeXML) | [header()](#header) | [headers()](#headers) | [id()](#id) | [info()](#info) | [infos()](#infos) | [is()](#is) | [mimeParams()](#mimeParams) | [mimeSubType()](#mimeSubType) | [mimeSuffix()](#mimeSuffix) | [mimeTree()](#mimeTree) | [mimeType()](#mimeType) | [payload()](#payload) | [raise()](#raise) | [status()](#status) | [times()](#times) | [url()](#url) | 





### Methods

#### __toString()

Returns HTTP response message

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `__toString() : string`


#### complain()

Log result depending on status code

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `complain(\Psr\Log\LoggerInterface  $logger, int  $min_level = 3, array  $context = []) : void`


#### contentType()

Condensed MIME content type

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `contentType(?string  $type = null, ?string  $subtype = null) : string`


#### cookie()

Get a cookie

> Returns null when cookie not found
Returns string when cookie is found and $verbose is false
Returns array when cookie is found and $verbose is true
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `cookie(string  $name, bool  $verbose = false) : null|string|array`


#### cookies()

Get all cookies

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `cookies() : array`


#### decode()

Decode payload (generic method with auto-detection)

> Currently only JSON is supported.
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `decode(?string  $default_type = null) : mixed`


#### decodeJSON()

Decode JSON payload

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `decodeJSON(bool  $assoc = false) : mixed`


#### decodeXML()

Decode XML payload

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `decodeXML(int  $options) : \DOMDocument`


#### header()

HTTP response header

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `header(string  $key) : string|array`


#### headers()

HTTP response headers

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `headers(string  $key) : array`


#### id()

Unique ID of request

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `id() : string`


#### info()

cURL getinfo

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `info(string  $key, mixed  $default = null) : mixed`


#### infos()

cURL getinfo

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `infos() : array`


#### is()

Checks whether a HTTP status code matches

> ```php
$response->is(200); // matches only code 200
$response->is(30);  // matches 30x (300..309)
$response->is(4);   // matches 4xx (400..499)
```
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `is(int  $code) : bool`


#### mimeParams()

MIME parameters

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `mimeParams(?string  $default = null) : string`


#### mimeSubType()

MIME subtype

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `mimeSubType(?string  $default = null) : string`


#### mimeSuffix()

MIME suffix

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `mimeSuffix(?string  $default = null) : string`


#### mimeTree()

MIME subtree tree

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `mimeTree(?string  $default = null) : string`


#### mimeType()

Top-level MIME type

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `mimeType(?string  $default = null) : string`


#### payload()

Raw response body

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `payload() : string`


#### raise()

Throws this response as an runtime exception

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `raise(string  $reason, int  $code) : mixed`


#### status()

HTTP status code

> ```php
$response->status(1) === 2; // status code is 2xx
```
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `status(int  $digits = 3) : int`


#### times()

Return performance data

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `times() : float[]`


#### url()

Return request URI

> 
* Inherited from [\Curl\ObjCurl\Response](class-Response)

`public` `url(?string  $part = null) : mixed`







***
[\\](Home) » Classes » Response