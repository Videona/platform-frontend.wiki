Is just a service to substitute `$http`. It includes by default all the headers, content type and typical configuration. Also, exports the API url, for easily rename the domain (which is pure love for development/production environment changes).

# Index

 - [**Interface**](#interface)
	 - [url](#url)
	 - [token](#token)
	 - [setToken](#settokentoken)
	 - ~request~
	 - [get](#geturl-callback)
	 - [post](#posturl-data-callback)
	 - ~put~
	 - ~patch~
	 - [del](#delurl-data-callback)
 - [**Headers**](#headers)
	 - [Content/type](#content-type)
	 - [Authorization](#authorization)

# Interface
It exports this interface:
```javascript
{
	url: 'http://api.example.com',
	token: '',
	get: get,
	post: post,
	del: del,
	setToken: setToken,
}
```

## url
Define the API base url. This is frequently used in this way:
```javascript
function WhateverController(api) {
	// Log the route to 'whatever' resource in your api url
	console.log(api.url + '/whatever');
}
```

[_^ back to the top_](#index)

## token
> **Read only**. _Is strongly NOT RECOMMENDED to update the content of this param._

The API Authorization token (if any). By default, is empty. Should not be filled directly, but using the `setToken()` method. Usually, you should not need this parameter.

[_^ back to the top_](#index)


## setToken(token)
 - token `<String>`

Function to set the Authorization Token. It will set the `token` parameter, and prepare all the future requests to include the authorization header (format: `Authorization: Bearer ThisIsTheLongTokenYouProvidedAsParam`).

```javascript
function WhateverController(api) {
	// Add the token to the API
	api.setToken('eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ');
}
```

[_^ back to the top_](#index)

## ~request~
> Not exposed yet

[_^ back to the top_](#index)

## get(url, callback)
 - url `<String>`
 - callback `<function>`

Performs an HTTP GET request to specified url. Executes callback on finished.
```javascript
function WhateverController(api) {
	// Performs an GET request to api.example.com/whatever
	api.get(api.url + '/whatever', function (data, status, headers, config) { 
		// ... 
	});
}
```

[_^ back to the top_](#index)

## post(url, data, callback)
 - url `<String>`
 - data `<object>`
 - callback `<function>`

Performs an HTTP POST request to specified url with provided data as the body. Executes callback on finished.
```javascript
function WhateverController(api) {
	// Prepare the request body
	var data = {
		hello: 'world'
	};

	// Performs an POST request to api.example.com/whatever
	api.post(api.url + '/whatever', data, function (data, status, headers, config) { 
		// ... 
	});
}
```

[_^ back to the top_](#index)

## ~put~
> Not exposed yet

[_^ back to the top_](#index)

## ~patch~
> Not exposed yet

[_^ back to the top_](#index)

## del(url, data, callback)
 - url `<String>`
 - data `<object>`
 - callback `<function>`

Performs an HTTP DELETE request to specified url with provided data as the body. Executes callback on finished.
```javascript
function WhateverController(api) {
	// Prepare the request body
	var data = {
		hello: 'world'
	};

	// Performs an DELETE request to api.example.com/whatever
	api.del(api.url + '/whatever', data, function (data, status, headers, config) { 
		// ... 
	});
}
```
[_^ back to the top_](#index)


# Headers
This service also sets some headers. Here there is everything you need to know about this headers:

## Content-Type
Every request with data will have the content type in format `application/x-www-form-urlencoded`

[_^ back to the top_](#index)

## Authorization
We're be using [JSON Web Tokens (JWT)](https://jwt.io/) for authorization. So, when you set the token, every new request will contain an `authorization` header with a format like this:
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IlZpbW9qbyIsImRldmVsb3BlciI6dHJ1ZSwiZWFzdGVyIjoiZWdnIn0.FS0PQmIPDt_6mdGUYu0x09yiYm2hY1a1yFgw16f3X0Q
```

[_^ back to the top_](#index)
