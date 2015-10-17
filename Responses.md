## Debugging Connection Errors

If an exception is thrown while making the SOAP request then `$response->succeeded()` should return FALSE, 
additionally `$response->hasDebugInfo()` will return TRUE and there will be a message in `$response->getErrors()`

`$response->getDebugInfo()` returns an instance of \RoyalMail\Exceptions\ResponseException.


### Example
```php
$interface  = new \RoyalMail\RoyalMail([
      ... Connection Details ...
    ]);

$response = $interface->cancelShipment([... Request Parameters ...]);

// Exception thrown by Soap Connection.

$response->hasDebugInfo(); // returns TRUE

$debug_info = $response->getDebugInfo();

// Failure message (from SoapFault exception).
$debug_info->getMessage();         

// Configurations settings used to initialise the SOAP connection.
$debug_info->getConfig();          

// The request parameter array used to create the API action request.
$debug_info->getRequestInput(); 

// The SOAP XML as actually sent to the remote endpoint, including auth headers.
$debug_info->getSentRequest();    

// Protocol headers (e.g. proxy and login/pass for basic auth) - not used by RM.
$debug_info->getSentHeaders();   

// Raw XML response from API
$debug_info->getResponse();        

// Protocol headers from remote server.
$debug_info->getResponseHeaders(); 

// Returns the SoapFault exception caused by the connection failure
$debug_info->getSoapFault();       
                                   
// can use ususal Exception methods such as...
$debug_info->getSoapFault()->getTraceAsString();
```