The following parts of the OData specification are supported (or not) by the library.

## $count

Operator|Status
--- | ---
`$count=true` | implemented in Net.Http.OData 5.0
`$count=false` | implemented in Net.Http.OData 5.0

## $expand

Operator|Status
--- | ---
wildcard `$expand =*` | implemented in Net.Http.OData 5.0
properties `$expand=Orders` | implemented in Net.Http.OData 5.0
nested properties `$select=Orders/Product` | implemented in Net.Http.OData 5.0

## $filter

### Logical Operators

Operator|Status
--- | ---
eq | implemented in Net.Http.OData 5.0
ne | implemented in Net.Http.OData 5.0
gt | implemented in Net.Http.OData 5.0
ge | implemented in Net.Http.OData 5.0
lt | implemented in Net.Http.OData 5.0
le | implemented in Net.Http.OData 5.0
and | implemented in Net.Http.OData 5.0
or | implemented in Net.Http.OData 5.0
not | implemented in Net.Http.OData 5.0
has | implemented in Net.Http.OData 5.0

### Arithmetic Operators

Operator|Status
--- | ---
add | implemented in Net.Http.OData 5.0
sub | implemented in Net.Http.OData 5.0
mul | implemented in Net.Http.OData 5.0
div | implemented in Net.Http.OData 5.0
mod | implemented in Net.Http.OData 5.0

### Grouping Operators

Operator|Status
--- | ---
`()` Precedence Grouping | implemented in Net.Http.OData 5.0

### String Functions

Operator|Status
--- | ---
contains | implemented in Net.Http.OData 5.0
endswith | implemented in Net.Http.OData 5.0
startswith | implemented in Net.Http.OData 5.0
length | implemented in Net.Http.OData 5.0
indexof | implemented in Net.Http.OData 5.0
replace | implemented in Net.Http.OData 5.0
substring | implemented in Net.Http.OData 5.0
tolower | implemented in Net.Http.OData 5.0
toupper | implemented in Net.Http.OData 5.0
trim | implemented in Net.Http.OData 5.0
concat | implemented in Net.Http.OData 5.0

### Date Functions

Operator|Status
--- | ---
day | implemented in Net.Http.OData 5.0
days | not implemented
hour | implemented in Net.Http.OData 5.0
minute | implemented in Net.Http.OData 5.0
minutes | not implemented
month | implemented in Net.Http.OData 5.0
months | not implemented
second | implemented in Net.Http.OData 5.0
seconds | not implemented
year | implemented in Net.Http.OData 5.0
years | not implemented
now | implemented in Net.Http.OData 5.0
mindatetime | implemented in Net.Http.OData 5.0
maxdatetime | implemented in Net.Http.OData 5.0
fractionalseconds | implemented in Net.Http.OData 5.0

### Math Functions

Operator|Status
--- | ---
round | implemented in Net.Http.OData 5.0
floor | implemented in Net.Http.OData 5.0
ceiling | implemented in Net.Http.OData 5.0

### Type Functions

Operator|Status
--- | ---
IsOf | implemented in Net.Http.OData 5.0
Cast | implemented in Net.Http.OData 5.0

## $format

Operator|Status
--- | ---
`$format=atom` | implemented in Net.Http.OData 5.0
`$format=json` | implemented in Net.Http.OData 5.0
`$format=xml` | implemented in Net.Http.OData 5.0
`$format=application/...` | implemented in Net.Http.OData 5.0

## $orderby

Operator|Status
--- | ---
asc `$orderby=Name asc` | implemented in Net.Http.OData 5.0
desc `$orderby=Name desc` | implemented in Net.Http.OData 5.0

## $select

Operator|Status
--- | ---
wildcard `$select=*` | implemented in Net.Http.OData 5.0
properties `$select=Name, DateOfBirth` | implemented in Net.Http.OData 5.0
nested properties `$select=Address.Postcode` | implemented in Net.Http.OData 5.0

## $skip

Operator|Status
--- | ---
`$skip=10` | implemented in Net.Http.OData 5.0

## $top

Operator|Status
--- | ---
`$top=5` | implemented in Net.Http.OData 5.0