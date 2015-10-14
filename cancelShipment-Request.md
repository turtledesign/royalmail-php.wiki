### Example
---
```php
    $response = $interface->cancelShipment([
      'cancelShipments' => [
        'RQ221150289GB',
        'RQ221150290GB',
      ]
    ]);
```

### Keys
---
 * __cancelShipments:__ 
  * The shipment number/s to be cancelled 
  * (array, max length: 13)
