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

# Disk Format
## Inverted Index
The inverted index will have 2 components:
* Mapping from term (`name:john`) to `term_id`
* Posting list for each `term_id`
For the mapping from term to term_id, we will use [odht](https://docs.rs/odht/latest/odht/index.html). There is a small chance of hash collision, but we'll accept it.
For posting list, we will reuse the EF format implemented [here](https://github.com/hicder/muopdb/blob/master/rs/compression/src/elias_fano/ef.rs).

So to put it together, we will have the following format:
```
|Magic | Term Mapping | Posting List |
```

## Forward Index
We will store the forward index in the columnar format with pagination. That means, for each column, we will have something like:
```
|num_pages| offset_1 | start doc_id_1 | offset_2 | start doc_id_2 | ... | offset_p | start doc_id_p | page_1 | page_2 | ... | page_p |

num_pages = p
offset_i = offset of page i (8 bytes)
start doc_id_i = the first doc_id of page i (8 bytes)
```
For each page, it will depend on the type of data.

### Page
Each page will have 2 encodings: main type and rare types. Since we don't enforce type per field, customers could send different types for a field (even though it's probably rare). That means, main type refers to the most common type of that field, and rare types refers to the other types. In V0, we will only support main type (and throws exception when we see a rare type).

The reason why we separate 2 types is because: type checking is expensive! That means if we know that the column is of a single type, we can just skip the type checking, and handle the values directly (and in most cases, you can apply SIMD on it). That makes it a lot faster.

Each page will have the following format:
```
|header | serialized main type values | serialized rare types values |
```
Header will contain:
* Main type
* Bitmap for rare type
* Main type encoding
* Main type offset
* Main type length
* Rare types offset
* Rare types length

Rare types will be serialized with [`msgpack`](https://msgpack.org/index.html)
### Integer encoding
There are several ways we can encode integers:
* delta encoding
* varint encoding
* zigzag encoding
* FastPFOR

### String encoding
We will use dictionary encoding

### Floating point encoding
We will use either [Gorilla](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf) for floating point encoding.
