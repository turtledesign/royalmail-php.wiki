## Configuration for onboarding and live usage.

Authentification details are specified when instantiating a new instance of the RoyalMail class. 


```php
    $interface  = new \RoyalMail\RoyalMail([
      'mode'           => 'onboarding', // or 'live' once all required tests are passed and switching to production use.
      'application_id' => '9876543210',
      'transaction_id' => 'your-shipment-number',
      'username'       => 'your-username',
      'password'       => 'your-password',
      'soap_client_options' => [
        'local_cert' => '/full/path/to/your/certificate.pem', 
      ],
    ]);
```

It is also possible to configure (or update) the details after instantiation.  The details are required before any remote connection (i.e. not in development mode).


```php
    $interface  = new \RoyalMail\RoyalMail;

    $interface->configure([
      'mode'           => 'onboarding',
      'application_id' => '9876543210',
      'transaction_id' => 'your-shipment-number',
      'username'       => 'your-username',
      'password'       => 'your-password',
      'soap_client_options' => [
        'local_cert' => '/full/path/to/your/certificate.pem', 
      ],
    ]));
```

The transaction ID is your order/shipment reference and should contain only the characters ‘a-z’, ‘A-Z’, ‘0-9’, ‘/’ and ‘-’.

If multiple API calls are being made in the same session then new transaction ids can be submitted with each as part of the action parameter array.

```php
    $interface  = new \RoyalMail\RoyalMail([
      'mode'           => 'onboarding',
      'application_id' => '9876543210',
      'transaction_id' => 'your-shipment-number',
      'username'       => 'your-username',
      'password'       => 'your-password',
      'soap_client_options' => [
        'local_cert' => '/full/path/to/your/certificate.pem', 
      ],
    ]);

    // First API action call with transaction ID set when instantiated.
    $interface->cancelShipment([
      'cancelShipments' => ['ABC123']
    ]);

    // Another API action call relating to a different order...
    $interface->cancelShipment([
      'transaction_id' => 'your-next-shipment-number', 
      'cancelShipments' => ['DEF456']
    ]);

```
