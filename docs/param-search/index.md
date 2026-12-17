---
layout: page
---
# HuBMAP Parameterized Search

## Overview:
The HuBMAP parameterized search endpoint provides an option for a simpler programmatic search mechanism vs using the full search-api `/search` endpoints. Both the `/param-search` and `/search` endpoints are backed by Elasticsearch indices, but the parameterized search facility follows a simple RESTful parameter scheme vs the complicated Elasticsearch json query syntax used by the full `/search` mechanism. The `/param-search` endpoint searches for specific values of attributes, and for ranges of numeric and timestamp attributes.  The specified search attributes are either all "AND'ed" together or all "OR'ed" together, unlike the full logic and attribute types available in the [Elasticsearch supported queries](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-query-string-query.html) available in the full `/search` endpoint.

This page documents usage of the `/param-search` endpoint as an alternative to the fully documented [HuBMAP Search API](https://smart-api.info/ui/7aaf02b838022d564da776b03f357158).  That document details use of the more capable, but more complicated, `/search` endpoint, and has less detail of the `/param-search` endpoint than this document.

## Description: 
The `/param-search/<entity-type>` endpoint of the [HuBMAP Search API service](https://smart-api.info/ui/7aaf02b838022d564da776b03f357158) is a RESTful search interface allowing simple attribute matching by providing attribute value pairs as query parameters at the end of the RESTful URL call.  Multiple query parameters can be provided, either all joined with `&` to "AND" them together, or all joined with `|` to "OR" them together as a query is formed.

For example the URL `https://search.api.hubmapconsortium.org/v3/param-search/entity-type?param1=valueA&param2=valueB&param3=valueC` will find all entities of type "entity-type" where entity.param1 equals "valueA" and entity.param2 equals "valueB" and entity.param3 equals "valueC". Alternatively, `https://search.api.hubmapconsortium.org/v3/param-search/entity-type?param1=valueA|param1=valueB|param1=valueC` will find all entities of type "entity-type" where entity.param1 equals "valueA", "valueB" or "valueC".  A value can also be a range of a number or a timestamp, as in `param1=valueLOW..valueHIGH`.

The number of matches a search can return is limited, see [Limit on the number of matches](#limit-on-the-number-of-matches).

For an example of how to use the `produce-clt-manifest` option (described below), see the [Example Query and Download page](data-query-download-example.html)

### Inputs
 - \<entity-type\> The type of entity to search for provided as an in-URL resource parameter after the `/param-search/` endpoint name. Note valid entity types are plural:
   - `donors` See the [Donor Schema](schema-donor.html) for the list of queryable Donor parameters.
   - `samples` See the [Sample Schema](schema-sample.html) for the list of queryable Sample parameters.
   - `datasets` See the [Dataset Schema](schema-dataset.html) for the list of queryable Dataset parameters.
     - Note that `datasets` is the only meaningful \<entity-type\> to use with the `produce-clt-manifest` option.  Using it with other \<entity-type\> values will result in an [HTTP 204 Error](#response-code-204).
 - attribute value pairs specify query parameters i.e `attribute-name=value`. The upper limit on query parameters is based on maximum URL length.  Multiple pairs are either all joined with `&` (an AND search) or all joined with `|` (an OR search). See [Combining search parameters: AND and OR](#combining-search-parameters-and-and-or).  An attribute name can only be included once in the attribute value pairs of an AND search.  In an OR search an attribute name can be repeated.  A request with no pairs matches every entity of the entity type, which will typically exceed the [limit on the number of matches](#limit-on-the-number-of-matches).
Example call: `/param-search/datasets?dataset_type=CODEX&status=Published` will return all datasets of type CODEX that are published.
 - The optional endpoint parameter `produce-clt-manifest=true` is actually a command and is not part of the QDSL query posted to Elasticsearch. The command will cause a list in the format of a manifest of unique Dataset IDs for each Dataset matching the query.  The manifest is directly usable by the [HuBMAP Command Line Transfer Tool](../clt/index.html) to download the full Datasets via the HuBMAP Globus Endpoint. The typical JSON of Elasticsearch Documents of matching entities will not be included.  `produce-clt-manifest=true` can be anywhere in the request parameters, joined with `&` or with `|`, and will be processed correctly.

The parameter names can be top level or nested attributes from any of the entities.  For example `/param-search/datasets?dataset_type=CODEX` queries the top level Dataset attribute `dataset_type`, whereas `/param-search/datasets?metadata.is_targeted=Yes` queries the `is_targeted` attribute that is nested under `metadata`.  Attribute names are case sensitive.  An attribute name that is not in the search index returns an [HTTP 400 Error](#response-code-400).

Attribute values are not case sensitive for parameterized search (which may be different from other services for searching the same data.)

### Combining search parameters: AND and OR
 - **AND:** join the attribute value pairs with `&`.  `dataset_type=CODEX&status=Published` finds datasets that are CODEX **and** published.  An attribute name can only be used once.
 - **OR:** join the attribute value pairs with `|`.  `created_timestamp=2024-03-15|created_timestamp=2024-03-18` finds datasets created on March 15 **or** on March 18, 2024.  The same attribute name can be used more than once, and different attributes can be combined: `status=QA|dataset_type=CODEX`.  Some HTTP clients send `|` as `%7C`, which means the same thing.
 - A value cannot itself contain a `|` character.
 - A search is either an AND search or an OR search.  The two cannot be mixed in one request (`a=1&b=2|c=3` is refused with an HTTP `400` response.)  There is no grouping with parentheses and no nesting.  For anything more complex use the full `/search` endpoint.
 - The entity type in the URL always applies.  `/param-search/datasets?...` only ever returns datasets, no matter what attribute parameters are used in the search.
 - The `produce-clt-manifest=true` command is not a query parameter.  It is taken out of the request wherever it is, and the rest is the AND or OR list.

### Ranges
A value of the form `low..high` searches for attribute values from `low` to `high`:
 - The value of both ends are included in matching. `low` cannot be greater than `high`.
 - Either end of the range can be left out, but one is needed. `files.size=1000000..` matches Datasets that have a file of 1,000,000 bytes or more. `created_timestamp=..2023-12-31` matches Datasets created up to the end of December 31, 2023.
 - A single value without `..` is an exact match, not a range.
 - A range can be used in an AND search or in an OR search like any other value, for example `created_timestamp=2024-01-01..2024-01-31&dataset_type=CODEX`.
 - Only attributes that the search index stores as numbers or as timestamps accept a range.  Asking for a range of any other attribute returns an HTTP `400`.  Please note many attributes that look numeric are stored as text and cannot be searched by range.  For example `metadata.thickness_value` and `metadata.warm_ischemia_time_value` are text attributes in Elasticsearch Documents.
 - Timestamp attributes are `created_timestamp`, `last_modified_timestamp` and `published_timestamp`, and the same three attributes nested under the related entities, such as `origin_samples.created_timestamp` and `donor.last_modified_timestamp`.
 - Numeric attributes include `files.size`, `metadata.ablation_frequency_value`, and `ingest_metadata.segmentation_metadata.ACVF`, `.Mean_SNZ` and `.QualityScore`.  Searches made with a consortium login can also use `metadata.file_row`.  The numeric and timestamp attribute types are verified in the search index and can change as new kinds of data are added.
 - A boolean attribute, such as `contains_human_genetic_sequences`, `files.is_data_product` or `files.is_qa_qc`, is searched with the exact value `true` or `false` in any letter case, and takes no range.

#### Dates and times
The value of a timestamp attribute is stored as the number of milliseconds since 1970-01-01T00:00:00.000Z.  A date or time written in the [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) forms below is converted to that number for the comparison:

| Resolution                 | Format                      | Example                   |
|----------------------------|-----------------------------|---------------------------|
| Day (the least precise)    | `YYYY-MM-DD`                | `2024-03-15`              |
| Minute                     | `YYYY-MM-DDThh:mm`          | `2024-03-15T10:30`        |
| Second                     | `YYYY-MM-DDThh:mm:ss`       | `2024-03-15T10:30:45`     |
| Millisecond (the most precise) | `YYYY-MM-DDThh:mm:ss.sss` | `2024-03-15T10:30:45.123` |

 - A date without a time is the **whole day**, in UTC.  As the low end of a range it is the start of the day, as the high end it is the last millisecond of the day, and as an exact match (`created_timestamp=2024-03-15`) it matches everything created on that day.
 - A date with a time is **one instant**: `2024-03-15T10:30` is 10:30:00.000.  If seconds or milliseconds are left out they are zero.  The fraction of a second has exactly three digits.
 - A time is UTC unless it ends with an offset: `Z` for UTC, or `+hh:mm` or `-hh:mm`, as in `2024-03-15T10:30:45.123+01:00`.  In a URL the `+` must be sent as `%2B`, as in `2024-03-15T10:30:45.123%2B01:00`, because a bare `+` is read as a space.
 - Write the year with four digits, the month, day, hour, minute and second with two, the `T` in upper case, and the hour from 00 to 23.  A date that does not exist, such as `2024-02-30`, returns a `400`.
 - A whole number is not a date: it is the number that is stored.  For a timestamp that is milliseconds since 1970, so `created_timestamp=2024..2025` does not mean the years 2024 and 2025: it searches for those two numbers and finds nothing, and `20240315` is the number 20,240,315 and not March 15, 2024.  Use `2024-01-01..2025-12-31` for the years.
 - These are the only forms that are specified.  The service reads dates with the date functions of the version of Python that it runs, so other forms that resemble ISO 8601 may work with one version of Python and not another.  Such forms are not assured of working now or in the future.  Use the forms above.

### Limit on the number of matches
The JSON body returned by a parameterized search is capped below 500 matches.  A search that matches 500 or more Elasticsearch Documents is refused with response code `422` and an error message in the JSON body.  Broad searches, such as only specifying `status=Published`, will typically exceed the match cap.

Responses are also limited to less than 10MB, which may occur even though fewer than 500 Elasticsearch documents are returned as matches.  This will result in an HTTP 303 code, and the response body will be a URL to follow to retrieve the results from an AWS S3 Bucket.

There is no paging mechanism to retrieve results, as the more powerful /search endpoint supports.

### HTTP Responses
#### Response Code: `200`:
When at least one entity matches the query, a 200 HTTP response code and response body are returned.  If the query parameter `produce-clt-manifest=true` was part of the request, the response body will be a list of ids of all matching datasets, one per line.  Otherwise, the response body will be a json array of all Elasticsearch Documents matching the query parameters.

A query which matches nothing will return a `404` response if `produce-clt-manifest=true`.  Otherwise, it will return a 200 with an empty json array.

#### Response Code `204`:
Specific to `produce-clt-manifest=true` queries, this code is returned when there are no Datasets to put in the manifest because any matched documents were for another entity type e.g. Samples.

#### Response Code: `303`:
HTTP responses which are too large for the AWS Gateway to return (10MB or more) are put in an AWS S3 Bucket for retrieval.  A 303 HTTP response code will be returned with the redirect URL where the query can be retrieved as the response body. Note that, for the `/param-search` endpoint, the JSON in the S3 Bucket will still have fewer matches than the [limit](#limit-on-the-number-of-matches).  Also note, the URL is designed to expire after an hour.

#### Response Code `400`:
The request cannot be turned into a search.  The response body is JSON with the explanation in its `error` property.

#### Response Code `404`:
When `produce-clt-manifest=true` is included and no entities match the query, a 404 HTTP response code is returned.

#### Response Code `422`:
The search found 500 or more matching Documents in Elasticsearch.  The response body JSON will contain an `error` property indicating the search should be narrowed.  See [Limit on the number of matches](#limit-on-the-number-of-matches).

#### Response Code `504`:
If an HTTP response with Elasticsearch query results cannot be returned within the time limitations of the AWS Gateway, an HTTP 504 code will be the response.  Try refining your query.

Each document in the `entities` indices contains information about one entity in a Dataset.  The structure of these documents is described below.

## Examples:
---
To find all Datasets of type `RNAseq` where specific molecules are not targeted for detection, and that were created in the first quarter of 2024, use this query:
```
 GET https://search.api.hubmapconsortium.org/v3/param-search/datasets?dataset_type=RNAseq&metadata.is_targeted=No&created_timestamp=2024-01-01..2024-03-31
```

A json array containing Dataset objects will be returned.  The date range is there to keep the number of matches under the [limit on the number of matches](#limit-on-the-number-of-matches).

---

To find all ATACseq datasets (`dataset_type=ATACseq`) that were run on tissue from a right lung (`origin_samples.organ=RL`):
```
 GET https://search.api.hubmapconsortium.org/v3/param-search/datasets?origin_samples.organ=RL&dataset_type=ATACseq
```
A json array containing Dataset objects will be returned.

---

To run the same query finding all ATACseq datasets, but produce a manifest file to download all of the data instead of producing the JSON of all dataset information, add the `produce-clt-manifest=true` option
```
 GET https://search.api.hubmapconsortium.org/v3/param-search/datasets?origin_samples.organ=RL&dataset_type=ATACseq&produce-clt-manifest=true
```

This will produce a list of dataset ids in a format usable by the [HuBMAP Command Line Transfer Tool](../clt/index.html) to download the data.  A Linux/MAC command line example of how to produce a manifest file:

```
curl "https://search.api.hubmapconsortium.org/v3/param-search/datasets?origin_samples.organ=RL&dataset_type=ATACseq&produce-clt-manifest=true" > manifest.out
```

---

To find datasets that were created on March 15 or on March 18, 2024 (an OR search, joining the two with `|`):
```
 GET https://search.api.hubmapconsortium.org/v3/param-search/datasets?created_timestamp=2024-03-15|created_timestamp=2024-03-18
```

---

To find all CODEX datasets created in the first quarter of 2024 (an AND search with a range):
```
 GET https://search.api.hubmapconsortium.org/v3/param-search/datasets?dataset_type=CODEX&created_timestamp=2024-01-01..2024-03-31
```

---

To find datasets published on or after January 1, 2024 that were created in 2023:
```
 GET https://search.api.hubmapconsortium.org/v3/param-search/datasets?published_timestamp=2024-01-01..&created_timestamp=2023-01-01..2023-12-31
```
The first range has no high end, and the second range has both ends.

---

To find datasets that were created at a particular moment, with the time in UTC (an exact match of a date and time):
```
 GET https://search.api.hubmapconsortium.org/v3/param-search/datasets?created_timestamp=2024-03-15T10:30:45.123
```

---

To find datasets that have a file with a size in a range, here from 1971 to 2028 bytes, among those created on March 15, 2024:
```
 GET https://search.api.hubmapconsortium.org/v3/param-search/datasets?files.size=1971..2028&created_timestamp=2024-03-15
```

---

To find datasets that contain human genetic sequences, created on March 15, 2024 (a boolean attribute):
```
 GET https://search.api.hubmapconsortium.org/v3/param-search/datasets?contains_human_genetic_sequences=true&created_timestamp=2024-03-15
```

---

To produce a manifest of the datasets that were created in either of two date ranges, with the `produce-clt-manifest=true` command added at the end:
```
 GET https://search.api.hubmapconsortium.org/v3/param-search/datasets?created_timestamp=2024-01-01..2024-01-31|created_timestamp=2024-03-01..2024-03-31&produce-clt-manifest=true
```

---

A search that is too broad is refused:
```
 GET https://search.api.hubmapconsortium.org/v3/param-search/datasets?status=Published
```
returns the response code `422`, with `Parameterized searching is capped at 500 matches. Narrow your search.` in the `error` property of the json.  Adding a date range, as in `status=Published&created_timestamp=2024-03-01..2024-03-31`, narrows it.

---

## Common document elements:

Stored documents are enhanced with the following attributes for convenient use within the JSON response.

| Document Element      | Description                                                                                           |
|-----------------------|-------------------------------------------------------------------------------------------------------|
| ancestor_ids          | A Javascript array with identifiers for all ancestors of the entity                                   |
| ancestors             | A Javascript array with a JSON object for each ancestor of the entity                                 |
| descendant_ids        | A Javascript array with identifiers for all descendants of the entity                                 |
| descendants           | A Javascript array with a JSON object for each descendant of the entity                               |
| display_subtype       | A string with the name of the entity's type                                                           |
| donor                 | A JSON object with information for the Donor associated with the entity                               |
| immediate_ancestors   | A Javascript array with a JSON object for the subset of ancestors which are "a parent to" the entity  |
| immediate_descendants | A Javascript array with a JSON object for the subset of descendants which are "a child of" the entity |
| index_version         | A string indicating the version of the indexing software used to create the document in the index     |
| origin_sample         | A JSON object with information for the ancestor Sample associated with the entity                     |
| origin_samples        | A Javascript array with a JSON object for the ancestor Sample associated with the entity              |
