It is possible to split up the request process in development mode to test things more atomically and access the request at different stages to verify and debug.


### Stage by Stage Example
```php

// Config details required to generate auth header, dummy values can be used.
$interface  = new \RoyalMail\RoyalMail([ 
      'application_id' => '9876543210',
      'transaction_id' => '1234',
      'username'       => 'username',
      'password'       => 'password',
    ]);

$sample_params = $interface
                   ->getDevelopmentHelper()
                   ->getSampleRequest('createShipment');


// Example of expected input format for the createShipment action.
print_r($sample_params);  


// Values are validated and filtered, including default + auto values. 
$built_params = $interface->buildRequest('createShipment', $sample_params);


// Input mapped to the format required for the SOAP WSDL.
print_r($built_params); 
                          

$connector     = $interface->getConnector();
$raw_response  = $connector->request('createShipment', $built_params);


// The actual Soap XML that would be sent to the remote system.
// Will include the soap auth headers if username and password were given.
print_r($connector->getAPIFormattedRequest());


// The PHP SoapClient interpreted response 
//   - XML converted into a structure of StdObject/s and arrays.
print_r($raw_response);


$response = $interface->interpretResponse('createShipment', $raw_response);

// The mapped/simplified response in array format 
// (n.b. may contain objects for values such as DateTime/s & decoded binaries).
print_r($response->asArray());


```

Alternatively, to get the response as an array of purely string values, i.e. no DateTime objects 
or decoded binaries (they will be base 64 encoded):

```php

$response = $interface->interpretResponse(
              'createShipment', 
              $raw_response, ['params' => ['text_only' => TRUE]]
            );

// As above but text only.
print_r($response->asArray());

```