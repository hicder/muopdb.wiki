Status: **WIP**

# Introduction
Hybrid Search means we will combine kNN search with keyword search for better accuracy. For example, we have the following documents:
```
# Doc 1
{
    "id": "685a4143-b555-469a-9436-ede427733f09",
    "doc_id": 1,
    "vector": [1.0, 2.0, 3.0],
    "fields": {
        "age": 32,
        "name": "John Appleseed"
        "job": "Software Engineer"
    }
}

# Doc 2
{
    "id": "0a16c3f6-d05c-44ac-bd99-f41b4c8cc185",
    "doc_id": 2,
    "vector": [3.0, 4.0, 5.0],
    "fields": {
        "age": 33,
        "name": "John Doe"
        "job": "Mechanical Engineer"
    }
}
```

And if we want to search:
```
{
    "query": {
        "vector": [1.0, 2.0, 3.0],
        "k": 10,
        "filter": {
            "name": "John"
            "job": "Software Engineer"
        }
    }
}
```

This should return id `685a4143-b555-469a-9436-ede427733f09`

# Implementation
We will implement keyword search with 2 prong approach:
* Inverted Index
* Forward Index

Inverted Index is better if the cardinality of the field is low. Forward Index is better if the cardinality of the field is high.
## Inverted Index
Inverted index means we will have a map from keyword to a list of documents that contains that keyword. For example, from our previous examples, we will have the following posting lists:
```
name:john -> [1, 2]
name:appleseed -> [1]
name:doe -> [2]
job:software -> [1]
job:engineer -> [1, 2]
job:mechanical -> [2]
```

If we want to find all John's who is an software engineer, we will intersect the posting lists `name:john` and `job:engineer`, and we will get `[1, 2]`. Then we will intersect that with `job:software`, and we will get `[1]`.

## Forward Index
Forward Index contains the value for each field for each document. For example, from our previous examples, we will have the following forward index (we will store in columnar format):
```
field:name
doc_id:1 -> "John Appleseed"
doc_id:2 -> "John Doe"

field:job
doc_id:1 -> "Software Engineer"
doc_id:2 -> "Mechanical Engineer"

field:age
doc_id:1 -> 32
doc_id:2 -> 33
```
As we scan the posting list, we can lookup the value of the field from the forward index for filtering.

## Combining indices
We can decide to use inverted index or forward index based on the cardinality of the field, during either indexing or query time.