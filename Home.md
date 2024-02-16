# EPCIS CosmosDB

## Presentation

This repository is an implementation of the EPCIS 2.0 specification using Azure CosmosDB as storage.
The goal is to support all EPCIS 2.0 features and formats, i.e. JSON and XML.

Backward compatibility with EPCIS 1.x is not guaranteed at that time; expecially because of the REST vs SOAP query endpoints.

## Architecture

The repository requires the following elements:
- .NET Core API
- CosmosDB
- Storage *(Blob Storage)*

### Capture

The EPCIS 2.0 specification states that document capture should be asynchronous. In order to do this the repository will store the request in the blob storage and a background task will process it asynchronously.

### Query

The query part, synchronous, will be done directly against CosmosDB. As each event is self-sufficient, the document store seems appropriate to store the events.

## Storage

The EPCIS events will be stored in CosmosDB using JSON format.

```
{
  "id": "...",
  "EventType": "ObjectEvent",
  "Action": "ADD",
  "EventTime": "2024-02-16T16:58:00Z",
  "EventTimeZoneOffset": "+02:00",
  "RecordTime": "2024-16-16T17:00:00Z",
  "BusinessLocation": {
    "Id": "loc:id",
    "Fields": []
  },
  "BusinessStep": "...",
  "Epcs":[
    {
      "Type": "OutputEpc",
      "RawValue": "urn:epc:...", // For Never-Translate queries
      "DigitalLink": "https://id.gs1.com/...",
      "UrnValue": "urn:epc:...",
    }
  ],
  "EpcClasses":[
    {
      "Type": "InputQuantity",
      "RawValue": "urn:epc:...", // For Never-Translate queries
      "DigitalLink": "https://id.gs1.com/...",
      "UrnValue": "urn:epc:...",
      "UnitOfMeasure": "KGM",
      "Quantity": 0.250
    } 
  ],
  "Fields":[
    {
      "Id": 1,
      "ParentId": null,
      "Type": "Extension",
      "Namespace": "https://epcis.com/test",
      "Name": "fieldName",
      "RawValue": "value",
      "NumericValue": null,
      "DateValue": null
    }
  ]
}
```

*TODO: complete the example with all possible fields.*

This format allows for performant queries and is representation-agnostic so it can be formatted later in either XML or JSON easily