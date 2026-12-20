---
layout: single
title: "Fixing IllegalArgumentException in Elasticsearch"
date: 2021-03-21 09:08:53 +0200
categories: development
comments: true
lang: en
tags: elasticsearch
image: images/elasticsearch_half_float.png
---

{:refdef: style="text-align: center;"}
![dist files]({{ site.baseurl }}/images/elasticsearch_error.png)
{: refdef}

In the following post, we are going to see how to solve an error that I found in an application that is using Elasticsearch as storage.

What is Elasticsearch?
-----------------------------
Elasticsearch is a non-relational database that is powerful for doing searches by text. The definition from <a href="https://en.wikipedia.org/wiki/Elasticsearch">wikipedia</a>:

> Elasticsearch is a search engine based on the Lucene library. It provides a distributed, multitenant-capable full-text search engine with an HTTP web interface and schema-free JSON documents

I have used it to store millions of documents for things like storing prices searched. 

Error found in the logs
-----------------------------
Some days ago I found the following error in the logs of the application that I was working on:

> Caused by: ElasticsearchException[Elasticsearch exception [type=illegal_argument_exception, reason=[half_float] supports only finite values, but got [94433.46]]]

According to the elasticsearch <a href="https://www.elastic.co/guide/en/elasticsearch/reference/6.8/number.html">documentation</a> a `half_float` is a 16-bit floating point number whose maximum value is `65504`. If we try to insert a document with a higher value, it overflows to infinity and we receive the previous error. 

Index with the wrong mapping 
--------------------------------------

Looking at the mappings of the existing index I could see that there were fields with this `half_float`

```json
"opnl_flights_ow_v2": {
    "mappings": {
      "_doc": {
        "properties": {
          "prices": {
            "properties": {
              "PRICE": {
                "properties": {
                  "amount": {
                    "type": "half_float",
                    "index": false
                  },
                  "currency": {
                    "type": "keyword",
                    "index": false
                  }
                }
              }
            }
          }
        }
      }
    }
}
```

How to fix the error
-----------------------------

The first idea is to update the mapping of the existing index and change `amount` to `float`. It does not work: Elasticsearch does not allow changing the type of a field that is already mapped, and the request fails with an error like `mapper [prices.PRICE.amount] cannot be changed from type [half_float] to [float]`. Even if a bigger type looks compatible, the data is already stored in the index as `half_float`, so the only way is to **create a new index with the right mapping and reindex** the documents into it.

**1. Create the new index** with the same settings and mappings as the old one, but with `amount` as `float` (you can copy them from `GET /opnl_flights_ow_v2`):

```console
curl -XPUT 'http://localhost:9200/opnl_flights_ow_v3' -H 'Content-Type: application/json' -d '
{
  "mappings": {
    "_doc": {
      "properties": {
        "prices": {
          "properties": {
            "PRICE": {
              "properties": {
                "amount": { "type": "float", "index": false },
                "currency": { "type": "keyword", "index": false }
              }
            }
          }
        }
      }
    }
  }
}'
```

**2. Copy the documents** from the old index to the new one with the <a href="https://www.elastic.co/guide/en/elasticsearch/reference/6.8/docs-reindex.html">reindex API</a>:

```console
curl -XPOST 'http://localhost:9200/_reindex?wait_for_completion=false' -H 'Content-Type: application/json' -d '
{
  "source": { "index": "opnl_flights_ow_v2" },
  "dest":   { "index": "opnl_flights_ow_v3" }
}'
```

With millions of documents it can take a while, so `wait_for_completion=false` returns a task id that you can follow with `GET _tasks/{task_id}`.

**3. Switch the application** to the new index. If the application uses an alias, move it atomically so there is no downtime:

```console
curl -XPOST 'http://localhost:9200/_aliases' -H 'Content-Type: application/json' -d '
{
  "actions": [
    { "remove": { "index": "opnl_flights_ow_v2", "alias": "opnl_flights_ow" } },
    { "add":    { "index": "opnl_flights_ow_v3", "alias": "opnl_flights_ow" } }
  ]
}'
```

Once you have checked that the document count matches (`GET _cat/indices`) and the errors are gone, the old index can be deleted. Remember that documents written to the old index while the reindex is running are not copied, so pause the writes or run a second reindex for the latest changes.

## Conclusion

In this post, we have seen how to fix a `half_float` problem that we had in our Elasticsearch index where we were storing prices that were higher than the `half_float` maximum value. The mapping of an existing field cannot be changed, so the solution is to create a new index with the right type and reindex the data into it.

{:refdef: style="text-align: center;"}
![dist files]({{ site.baseurl }}/images/elasticsearch_ok.png)
{: refdef}

