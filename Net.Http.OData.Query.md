The Query Options describe an OData query which has been made against the OData service, the following classes and their public members are contained within the namespace `Net.Http.OData.Query`.

# Query

## FilterQueryOption

Contains deserialised values from the $filter query option.

|Property|Description|
|--------|-----------|
|QueryNode Expression { get; }|Gets the expression.|

## FormatQueryOption

Contains deserialised values from the $format query option.

|Property|Description|
|--------|-----------|
|MediaTypeHeaderValue MediaTypeHeaderValue { get; }|Gets the media type header value.|

## ODataQueryOptions

## ODataQueryOptionsValidator

## OrderByProperty

Represents an order by property expression in the $orderby query option.

|Property|Description|
|--------|-----------|
|OrderByDirection Direction { get; }|Gets the direction the property should be ordered by.|
|PropertyPath PropertyPath { get; }|Gets the property path to order by.|
|string RawValue { get; }|Gets the raw request value.|

## OrderByQueryOption

Contains deserialised values from the $orderby query option.

|Property|Description|
|--------|-----------|
|IReadOnlyList<OrderByProperty> Properties { get; }|Gets the properties the query should be ordered by.|

## QueryOption

The base class for an OData System Query Option.

|Property|Description|
|--------|-----------|
|string RawValue { get; }|Gets the raw request value.|

## SelectExpandQueryOption

Contains deserialised values from the $select or $expand query option.

|Property|Description|
|--------|-----------|
|IReadOnlyList<PropertyPath> PropertyPaths { get; }|Gets the property paths specified in the query.|

## SkipTokenQueryOption

Contains deserialised values from the $skiptoken query option.

# Binders

The library contains 3 base classes to help with parsing OData Queries. Although you do not have to use them, they are intended to make it easier to implement parsing logic. The classes are in the namespace `Net.Http.OData.Query.Binders`.

## AbstractFilterBinder

Provides a template for binding the `FilterQueryOption`

```csharp
public class FilterBinder : AbstractFilterBinder
{
    private StringBuilder _stringBuilder;

    public FilterBinder(StringBuilder stringBuilder) => _stringBuilder = stringBuilder;

    protected override void Bind(BinaryOperatorNode binaryOperatorNode)
    {
        _stringBuilder.AppendLine();

        Bind(binaryOperatorNode.Left);

        _stringBuilder.Append(binaryOperatorNode.OperatorKind.ToString());

        Bind(binaryOperatorNode.Right);
    }

    protected override void Bind(ConstantNode constantNode)
    {
        if (constantNode.EdmType == null)
        {
            _stringBuilder.Append("NULL");
        }
        else
        {
            _stringBuilder.Append(constantNode.Value.ToString());
        }
    }

    protected override void Bind(FunctionCallNode functionCallNode)
    {
        _stringBuilder.Append(functionCallNode.Name);

        foreach (var parameter in functionCallNode.Parameters)
        {
            Bind(parameter);
        }
    }

    protected override void Bind(PropertyAccessNode propertyAccessNode)
    {
        var propertyPath = propertyAccessNode.PropertyPath;

        while (propertyPath != null)
        {
            _stringBuilder.Append(propertyPath.Property.Name);

            if (propertyPath.Next != null)
            {
                _stringBuilder.Append(".");
            }

            propertyPath = propertyPath.Next;
        }

        _stringBuilder.AppendLine();
    }

    protected override void Bind(UnaryOperatorNode unaryOperatorNode)
    {
        _stringBuilder.Append(unaryOperatorNode.OperatorKind.ToString());

        Bind(unaryOperatorNode.Operand);
    }
}
```

## AbstractOrderByBinder

Provides a template for binding the `OrderByQueryOption`

```csharp
public class OrderByBinder : AbstractOrderByBinder
{
    private StringBuilder _stringBuilder;

    public OrderByBinder(StringBuilder stringBuilder) => _stringBuilder = stringBuilder;

    protected override void Bind(OrderByProperty orderByProperty)
    {
        var propertyPath = orderByProperty.PropertyPath;

        while (propertyPath != null)
        {
            _stringBuilder.Append(propertyPath.Property.Name);

            if (propertyPath.Next != null)
            {
                _stringBuilder.Append(".");
            }

            propertyPath = propertyPath.Next;
        }

        _stringBuilder.Append(" ").AppendLine(orderByProperty.Direction.ToString());
    }
}
```

## AbstractSelectExpandBinder

Provides a template for binding the `SelectExpandQueryOption`

```csharp
public class SelectExpandBinder : AbstractSelectExpandBinder
{
    private StringBuilder _stringBuilder;

    public SelectExpandBinder(StringBuilder stringBuilder) => _stringBuilder = stringBuilder;

    protected override void Bind(PropertyPath propertyPath)
    {
        while (propertyPath != null)
        {
            _stringBuilder.Append(propertyPath.Property.Name);

            if (propertyPath.Next != null)
            {
                _stringBuilder.Append(".");
            }

            propertyPath = propertyPath.Next;
        }

        _stringBuilder.AppendLine();
    }
}
```

## Example Usage
```csharp
var stringBuilder = new StringBuilder();

var selectExpandBinder = new SelectExpandBinder(stringBuilder);
selectExpandBinder.Bind(queryOptions.Select);
selectExpandBinder.Bind(queryOptions.Expand);

var filterBinder = new FilterBinder(stringBuilder);
filterBinder.Bind(queryOptions.Filter);

var orderByBinder = new OrderByBinder(stringBuilder);
orderByBinder.Bind(queryOptions.OrderBy);
```

# Expressions

## BinaryOperatorNode

## ConstantNode

## FunctionCallNode

## PropertyAccessNode

## PropertyPath

## QueryNode

The base class for a query node.

|Property|Description|
|--------|-----------|
|abstract QueryNodeKind Kind { get; }|Gets the kind of query node.|

## UnaryOperatorNode

Represents a property path.

|Property|Description|
|--------|-----------|
|PropertyPath Next { get; }|Gets the next property in the path being referenced in the query, or null if this instance is the last (or only) property in the path.|
|EdmProperty Property { get; }|Gets the [EdmProperty](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Entity-Data-Model#edmproperty) representing the property being referenced in the query.|