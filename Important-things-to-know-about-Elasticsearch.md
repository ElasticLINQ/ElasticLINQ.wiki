If you are coming from LINQ to SQL (or Entity Framework) and are not particularly familiar with Elasticsearch there are a few things you should know in order to get the results you expect.

## Number of results
Because Elasticsearch is designed for large quantities of data by default it will only return 10 results. This default is the same in ElasticLINQ. If you want more results then either: 

1. Set the `ElasticConnectionOptions.SearchSizeDefault` to a higher number, e.g. 10000
2. Add the `.Take()` operator to your query to specify how many results you want

## Text searching
By default text fields in Elasticsearch are analyzed and indexed to allow for efficient text searches.
This means you can no longer perform exact text matching.

e.g.
```csharp
var x = db.Query<Customers>().First(f => f.Name == "and");
```

Will return a whole number of results where 'and' is part of the name. Exact results depend on the analyzer being used.  

If you want exact matching on a field such as in text IDs etc. then it is necessary to do two things:

1. Specify the field is ['not_analyzed'](https://www.elastic.co/guide/en/elasticsearch/guide/current/mapping-intro.html) within the mapping for the type within Elasticsearch
2. Add the `[NotAnalyzed]` attribute to the property on your class so ElasticLINQ knows too

## Ordering

Ordering usually behaves as you'd expect however sorting on text fields that are analyzed as covered in the section above will also not behave as you want.

If it is important to order based on an analyzed text field consider sorting the results after they have been returned to the client. 

ElasticLINQ does not support sorting using:

1. [multifield](https://www.elastic.co/guide/en/elasticsearch/guide/current/multi-fields.html) at this time.
2. array or multi-valued fields
3. filters on nested object
4. specifying missing values come first or last

Sorting by other types, not analyzed fields etc. as well as multilevel and descending sorting is fully handled by `SortBy`/`SortByDescending`/`ThenBy`/`ThenByDescending` LINQ operations.

