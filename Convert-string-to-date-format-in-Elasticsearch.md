1. Create a new index with mapping
```
PUT source-index-1
{
  "mappings": {
    "doc": {
      "properties": {
        "field_name": {
          "type": "date",
          "format": "yyyy-MM-dd HH:mm:ss"
        }
      }
    }
  }
}
```

2. Reindex
```
POST _reindex
{
  "source": {
    "index": "source-index"
  },
  "dest": {
    "index": "source-index-1"
  }
}
```