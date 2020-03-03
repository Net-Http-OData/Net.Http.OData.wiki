The Metadata describes the entity sets and the Entity Data Model in the OData service, the following classes and their public members are contained within the namespace `Net.Http.OData.Metadata`.

## ServiceDocumentProvider

Provides the service document for the Entity Data Model which is exposed at `https://service/odata/`.

|Method|Description|
|------|-----------|
|static IEnumerable&lt;ServiceDocumentItem&gt; Create([EntityDataModel](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#entitydatamodel) entityDataModel, [ODataRequestOptions](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData#odatarequestoptions) requestOptions)|Creates the ServiceDocumentItems that represent the Entity Data Model.|

## XmlMetadataProvider

Provides the Metadata XML document for the Entity Data Model which is exposed at `https://service/odata/$metadata`.

|Method|Description|
|------|-----------|
|static XDocument Create([EntityDataModel](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#entitydatamodel) entityDataModel, [ODataServiceOptions](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData#odataserviceoptions) serviceOptions)|Creates an XDocument containing the Metadata XML document for the Entity Data Model.|