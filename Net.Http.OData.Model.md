The Entity Data Model describes the entities in the OData service, the following classes and their public members are contained within the namespace `Net.Http.OData.Model`.

## EdmCollectionType

Represents a collection type in the Entity Data Model.

|Property|Description|
|--------|-----------|
|[EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) ContainedType { get; }|Gets the EdmType contained in the collection.|

## EdmComplexType

Represents a complex type in the Entity Data Model.

|Property|Description|
|--------|-----------|
|[EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) BaseType { get; }|Gets the EdmType from which this EdmComplexType directly inherits.|
|IReadOnlyList&lt;[EdmProperty](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmproperty)&gt; Properties { get; }|Gets the properties defined on the type.|

|Method|Description|
|------|-----------|
|[EdmProperty](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmproperty) GetProperty(string name)|Gets the property with the specified name.|

## EdmEnumMember

Represents an enum member in the Entity Data Model.

|Property|Description|
|--------|-----------|
|string Name { get; }|Gets the name of the enum member.|
|int Value { get; }|Gets the integer value of the enum member.|

## EdmEnumType

Represents an Enum type in the Entity Data Model.

|Property|Description|
|--------|-----------|
|IReadOnlyList&lt;[EdmEnumMember](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmenummember)&gt; Members { get; }|Gets the EdmEnumMembers that represent the values of the underlying enum.|

|Method|Description|
|------|-----------|
|object GetClrValue(string value)|Gets the CLR Enum value for the specified Enum member in the Entity Data Model.|

## EdmPrimitiveType

Represents a primitive type in the Entity Data Model.

|Property|Description|
|------|-----------|
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) Binary { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) Boolean { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) Byte { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) Date { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) DateTimeOffset { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) Decimal { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) Double { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) Duration { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) Guid { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) Int16 { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) Int32 { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) Int64 { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) NullableBoolean { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) NullableByte { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) NullableDate { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) NullableDateTimeOffset { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) NullableDecimal { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) NullableDouble { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) NullableDuration { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) NullableGuid { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) NullableInt16 { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) NullableInt32 { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) NullableInt64 { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) NullableSByte { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) NullableSingle { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) NullableTimeOfDay { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) SByte { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) Single { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) Stream { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) String { get; }||
|static [EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) TimeOfDay { get; }||

## EdmProperty

Represents an entity property in the Entity Data Model.

|Property|Description|
|--------|-----------|
|PropertyInfo ClrProperty { get; }|Gets the CLR PropertyInfo for the property.|
|[EdmComplexType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmcomplextype) DeclaringType { get; }|Gets the type in the Entity Data Model which declares this property.|
|bool IsNavigable { get; }|Gets a value indicating whether the property is navigable (i.e. a navigation property).|
|bool IsNullable { get; }|Gets a value indicating whether the property is nullable.|
|string Name { get; }|Gets the name of the property.|
|[EdmType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmtype) PropertyType { get; }|Gets the type of the property in the Entity Data Model.|

## EdmType

Represents a type in the Entity Data Model.

|Property|Description|
|--------|-----------|
|Type ClrType { get; }|Gets the CLR type.|
|string FullName { get; }|Gets the full name.|
|string Name { get; }|Gets the name.|

## EntityDataModel

Represents the Entity Data Model.

|Property|Description|
|--------|-----------|
|static [EntityDataModel](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#entitydatamodel) Current { get; }|Gets the current Entity Data Model.|
|IReadOnlyDictionary<string, [EntitySet](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#entityset)> EntitySets { get; }|Gets the Entity Sets defined in the Entity Data Model.|

|Method|Description|
|------|-----------|
|[EntitySet](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#entityset) EntitySetForPath(string path)|Gets the EntitySet for the path segment of a URI.|

## EntityDataModelBuilder

Used to build the Entity Data Model using a fluent API, it should be used once at application startup.

|Method|Description|
|------|-----------|
|RegisterEntitySet<T>(string entitySetName, Expression<Func<T, object>> entityKeyExpression)|Registers an Entity Set of the specified type to the Entity Data Model with the specified name which can only be queried.|
|RegisterEntitySet<T>(string entitySetName, Expression<Func<T, object>> entityKeyExpression, Capabilities capabilities)|Registers an Entity Set of the specified type to the Entity Data Model with the specified name and Capabilities.|

## EntitySet

Represents an Entity Set in the Entity Data Model.

|Property|Description|
|--------|-----------|
|Capabilities Capabilities { get; }|Gets the Capabilities of the Entity Set.|
|[EdmComplexType](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmcomplextype) EdmType { get; }|Gets the EdmComplexType of the entities in the set.|
|[EdmProperty](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Net.Http.OData.Model#edmproperty) EntityKey { get; }|Gets the EdmProperty which is the entity key.|
|string Name { get; }|Gets the name of the Entity Set.|
