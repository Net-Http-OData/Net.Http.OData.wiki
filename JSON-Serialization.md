Due to the OData naming of certain properties, this library uses Json serialization attributes to specify the names (e.g. `@odata.count`).

The following serialisers (and versions) are currently catered or:

## Newtonsoft.Json (Json.net)

* The .NET Standard 2.0 build supports 10.0.1 (which is the minimum which supports .NET Standard 2.0) or later.
* The .NET 4.5 build supports 6.0.4 (which is the minimum supported by ASP.NET WebAPI) or later.

**Newtonsoft.Json.JsonSerializerSettings - expected configuration**

```csharp
ContractResolver = new CamelCasePropertyNamesContractResolver()
NullValueHandling = NullValueHandling.Ignore
```

## System.Text.Json

* The .NET Standard 2.0 build supports 4.6.0 or later.

**System.Text.Json.JsonSerializerOptions - expected configuration**

```csharp
IgnoreNullValues = true
PropertyNamingPolicy = JsonNamingPolicy.CamelCase
```

_Note: System.Text.Json doesn’t seem to honour the `PropertyNamingPolicy` for dynamic objects (ExpandoObject)_