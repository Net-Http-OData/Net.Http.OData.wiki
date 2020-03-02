The Query Options describe an OData query which has been made against the OData service, the following classes and their public members are contained within the namespace `Net.Http.OData.Query`.

# Query

## FilterQueryOption

## FormatQueryOption

## ODataQueryOptions

## ODataQueryOptionsValidator

## OrderByProperty

## OrderByQueryOption

## QueryOption

## SelectExpandQueryOption

## SkipTokenQueryOption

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

## PropertyPath

Represents a property path.

|Property|Description|
|--------|-----------|
|Next|Gets the next property in the path being referenced in the query, or null if this instance is the last (or only) property in the path.|
|Property|Gets the [EdmProperty](https://github.com/Net-Http-OData/Net.Http.OData/wiki/Entity-Data-Model#edmproperty) representing the property being referenced in the query.|