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