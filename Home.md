[![NuGet version](https://badge.fury.io/nu/Net.Http.OData.svg)](http://badge.fury.io/nu/Net.Http.OData)

**Net.Http.OData** is a .NET Standard library which makes it easy to consume an OData 4.0 Query.

Net.Http.OData was been extracted from the [Net.Http.WebApi.OData](https://github.com/Net-Http-OData/Net.Http.WebApi.OData) library to disconnect the core OData support from the ASP.NET WebApi implementation in that library. Going forward it will also be used to provide an ASP.NET Core implementation.

The initial migration was from Net.Http.WebApi.OData 4.2.1 and has had some enhancements and some breaking changes resulting in Net.Http.OData 5.0.0 (currently in preview).

For further details regarding the OData 4.0 specification, see:
* [Part 1 - Protocol](http://docs.oasis-open.org/odata/odata/v4.0/odata-v4.0-part1-protocol.html)
* [Part 2 - URL Conventions](http://docs.oasis-open.org/odata/odata/v4.0/odata-v4.0-part2-url-conventions.html)
* [Part 3 - Common Schema Definition Language (CSDL)](http://docs.oasis-open.org/odata/odata/v4.0/odata-v4.0-part3-csdl.html)