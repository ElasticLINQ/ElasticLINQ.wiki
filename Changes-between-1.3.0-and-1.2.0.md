## New support
* Top-level Any() and Any(i => predicate) operators
* .Query now supports && and || by mapping them to bool queries
* .Query that evaluates to true or false locally is mapped to match_all or not(match_all) as appropriate
* [Required] attribute on properties now indicates to Couchbase-style mapping that a nullable field can be used for type selection by adding Exists criteria to the filter

## Fixes
* Returns correct document types for Couchbase-style mappings when Where was a null test.

## Engineering
* Updated to latest XUnit (2.0.0-rc1), JSON.NET (6.0.8), NSubstitute (1.8.1.0), BCL.Build (1.0.21)

## Breaking changes

### Improved camel-case algorithm
The default ElasticMapping camel-cased JSON document properties from Pascal-case C# class properties by simply lower-casing the first letter.

A new algorithm now detects opening acronyms/all-caps. This means some properties such as "SSN", "ZIPCode" would have been "sSN" and "zIPCode". They are now "ssn" and "zipCode".

### IElasticMapping.GetTypeExistsCriteria is now GetTypeSelectionCriteria
If you are using the Elasticsearch type system or the supplied CouchbaseMapper this change is not breaking for you.

This method was always called when no criteria existed in the tree. This meant it was sometimes not called when it should (e.g. Where(x => x.Something == null)

The new behavior is that his method is now always called and any non-null result is merged into the filter criteria.