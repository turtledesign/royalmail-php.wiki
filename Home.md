# Documents

## Basic Usage

All interaction with the API module is done via the RoyalMail class.  By default it operates in a 'fake it while you make it' development mode, with no live contact made with the Royal Mail API server.  

The responses returned are from the sample files provided by RM and don't change according to the request parameters submitted.  

The request parameters _are_ validated, however, and parsed against the WSDL to verify they fit the required schema.

Additionally there is a development helper module which (so far) provides valid request parameter arrays to allow easy access to all the available responses.