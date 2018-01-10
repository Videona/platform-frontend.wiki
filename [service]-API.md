Is just a service to substitute `$http`. It includes by default all the headers, content type and typical configuration. Also, exports the API url, for easily rename the domain (which is pure love for development/production environment changes).

# Index

 - Interface
	 - url
	 - token
	 - getToken
	 - ~request~
	 - get
	 - post
	 - ~put~
	 - ~patch~
	 - del
 - Headers
	 - Authorization
	 - Content/type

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
Define the API base url. This is frequently used on this way:
```javascript
function WhateverController(api) {
	// Log the route to 'whatever' resource in your api url
	console.log(api.url + '/whatever');
}
```

## token
> **Read only**. _Is strongly NOT RECOMMENDED to update the content of this param._

The API Authorization token (if any). By default, is empty. Should not be filled directly, but using the `setToken()` method. Usually you should not need this parameter.


## setToken(token)
 - token `<String>`

Function to set the Authorization token. It will set the `token` parameter, and prepare all the future requests to include the authorization header (format: `Authorization: Bearer ThisIsTheLongTokenYouProvidedAsParam`).

```javascript
function WhateverController(api) {
	// Add the token to the API
	api.setToken('eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiYWRtaW4iOnRydWV9.TJVA95OrM7E2cBab30RMHrHDcEfxjoYZgeFONFh7HgQ');
}
```

## get(url, callback)
 - url `<String>`
 - callback `<function>`

Performs a HTTP GET request to specified url. Executes callback on finished.
```javascript
function WhateverController(api) {
	// Performs an GET request to api.example.com/whatever
	api.get(api.url + '/whatever', function (data, status, headers, config) { 
		// ... 
	});
}
```

## post(url, data, callback)
 - url `<String>`
 - data `<object>`
 - callback `<function>`

Performs a HTTP POST request to specified url with provided data as body. Executes callback on finished.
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

## del(url, data, callback)
 - url `<String>`
 - data `<object>`
 - callback `<function>`

Performs a HTTP DELETE request to specified url with provided data as body. Executes callback on finished.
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

## ~request~
> Not exposed yet
## ~put~
> Not exposed yet
## ~patch~
> Not exposed yet

# Headers

## Content-Type
Every request with data will has the content type in format `application/x-www-form-urlencoded`

## Authorization
We're be using [JSON Web Tokens (JWT)](https://jwt.io/) for authorization. So, when you set the token, every new request will contain an `authorization` header with a format like this:
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IlZpbW9qbyIsImRldmVsb3BlciI6dHJ1ZSwiZWFzdGVyIjoiZWdnIn0.FS0PQmIPDt_6mdGUYu0x09yiYm2hY1a1yFgw16f3X0Q
```

