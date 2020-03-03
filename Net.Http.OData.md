The `Net.Http.OData` namespace contains the following classes:

## ODataError

Represents the OData details of an error.

|Property|Description|
|--------|-----------|
|string Code { get; set; }|Gets or sets the error code.|
|string Message { get; set; }|Gets or sets the error message.|
|string Target { get; set; }|Gets or sets the error target.|

## ODataErrorContent

Represents the OData content of an error.

|Property|Description|
|--------|-----------|
|[ODataError](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData#odataerror) Error { get; set; }|Gets or sets the ODataError details.|

|Method|Description|
|------|-----------|
|static ODataErrorContent Create(int code, string message)|Creates a newODataErrorContent for the specified values.|
|static ODataErrorContent Create(int code, string message, string target)|Creates a newODataErrorContent for the specified values.|
|static ODataErrorContent Create(ODataException odataException)|Creates a new ODataErrorContent from the specified ODataException.|

## ODataRequestOptions

Contains OData options for the request.

|Property|Description|
|--------|-----------|
|ODataIsolationLevel IsolationLevel { get; }|Gets the OData-Isolation requested by the client, or None if not otherwise specified.|
|ODataMetadataLevel MetadataLevel { get; }|Gets the odata.metadata level specified in the ACCEPT header by the client, or Minimal if not otherwise specified.|
|Uri ServiceRootUri { get; }|Gets the root URI of the OData Service.|
|ODataVersion Version { get; }|Gets the OData-Version requested by the client, or the latest supported by this library if not otherwise specified.|

## ODataResponseContent

Used to return OData content.

|Property|Description|
|--------|-----------|
|string Context { get; set; }|Gets or sets the OData metadata context (@odata-context) for the response.|
|int? Count { get; set; }|Gets or sets the OData total count (@odata-count) for the response.|
|string NextLink { get; set; }|Gets or sets the OData next link (@odata-nextlink) for the response.|
|object Value { get; set; }|Gets or sets the OData value for the response (could be a single object or a collection.|

## ODataServiceOptions

Represents the OData service options for an OData service.

|Property|Description|
|--------|-----------|
|static ODataServiceOptions Default { get; }|Gets the default OData service options with the minimum and maximum versions as supported by the library.|
|ODataVersion MaxVersion { get; }|Gets the maximum OData version supported by the service.|
|ODataVersion MinVersion { get; }|Gets the minimum OData version supported by the service.|
|IReadOnlyCollection&lt;string&gt; SupportedFilterFunctions { get; }|Gets the functions supported in $filter queries by the service.|
|IReadOnlyCollection&lt;ODataMetadataLevel&gt; SupportedMetadataLevels { get; }|Gets the metadata levels supported by the service.|