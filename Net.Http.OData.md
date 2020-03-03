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

## ODataResponseContent

Used to return OData content.

|Property|Description|
|--------|-----------|
|string Context { get; set; }|Gets or sets the OData metadata context (@odata-context) for the response.|
|int? Count { get; set; }|Gets or sets the OData total count (@odata-count) for the response.|
|string NextLink { get; set; }|Gets or sets the OData next link (@odata-nextlink) for the response.|
|object Value { get; set; }|Gets or sets the OData value for the response (could be a single object or a collection.|