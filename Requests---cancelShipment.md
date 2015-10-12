

## keys
cancelShipments:
    _key: ~/shipmentNumber
    _multiple: { min: 1 }
    _help: "The shipment number to be cancelled"
    _validate:
      Length: { max: 13 }