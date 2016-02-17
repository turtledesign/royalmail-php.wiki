### Example (with only mandatory values).
---
```php
    $response = $interface->createShipment([
      'requestedShipment' => [
        'shipmentType'    => 'Delivery',
        'serviceType'     =>  'T',
        'serviceOffering' => 'TRM',

        'recipientContact' => [
          'name' => 'Mr Tom Smith',
        ],

        'recipientAddress' => [
          'addressLine1' => '44-46 Morningside Road',
          'postTown'     => 'Edinburgh',
          'postcode'     => 'Eh10 4Bf',
        ],
      ]
    ]);
```

### Keys
---

