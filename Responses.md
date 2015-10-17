## Debugging

If an exception is thrown making the SOAP request then `$response->succeeded()` should return false, additionally `$response->hasDebugInfo()` will return TRUE.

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

$debug_info->getMessage();         // Failure message (from SoapFault exception).

$debug_info->getConfig();          // Configurations settings used to initialise the SOAP connection.

$debug_info->getRequestInput();    // The request parameter array used to create the API action request.

$debug_info->getSentRequest();     // The SOAP XML as actually sent to the remote endpoint, including auth headers.

$debug_info->getSentHeaders();     // Protocol headers (e.g. proxy and login/pass for basic auth) - not used by RM.

$debug_info->getResponse();        // Raw XML response from API

$debug_info->getResponseHeaders(); // Protocol headers from remote server.

$debug_info->getSoapFault();       // Returns the SoapFault exception caused by the connection failure
                                   // can use ususal Exception methods such as...
                                   
$debug_info->getSoapFault()->getTraceAsString();
```