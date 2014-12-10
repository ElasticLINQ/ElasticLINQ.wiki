## New support
* Various facets by way of GroupBy/Count/Sum/Average/Min/Max etc.
* Counting the number of documents in a result via Count/LongCount
* HTTP GZip compression if available
* Deep property names and complex types 
* String.StartsWith/Contains/EndsWith inside .Query predicates
* Nullability inside .Where maps to Exists/Missing

## Fixes
* Individual field selects now work on Elasticsearch 1.0+
* Dispose First/Single enumerator, ElasticContext etc.
* Honor JsonPropertyName on properties to specify field name

## Breaking changes
* Enums default to being string instead of integer
* Query info now available via ToQueryInfo().Body/Url rather than ToElasticSearchQuery()

## Engineering
* Project level support for PCL libraries (not in NuGet package yet)
* Updated to latest XUnit and JSON.NET
* Expanded unit tests and XML comment documentations
