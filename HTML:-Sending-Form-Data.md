## Client Side
* The `<form> element sets how the data will be sent. 
* Its attributes are made to configure the request to be sent.
* The two most important attributes are `action` and `method`.

### Action Attribute
* Sets where the data gets sent. 
  * Absolute URL
  * Relative URL
  * Leaving blank sends data to the same page that the form is on.

### Method Attribute
* Sets how the data is sent.
  * Used by the browser to request that the server to send back a certain resource.
  * **GET Method**
    * Form data sent is appended to the URL.
  * **POST Method**
    * Form data sent is appended to the body of the HTTP request.

## Server Side
* Whichever method is used, the server receives a string that it will parse in order to get the data as a list of key/value pairs.
* The way the list is accessed is dependent on the development platform being used.
