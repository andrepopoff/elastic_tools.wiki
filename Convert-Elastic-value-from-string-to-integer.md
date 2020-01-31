1. Reindex
```
POST _reindex
{
  "source": {
    "index": "source-index"
  },
  "dest": {
    "index": "source-index-1",
  }
}
```

2. Remove a source index
```
DELETE source-index
```

3. Create a convert pipeline
```
PUT _ingest/pipeline/my_pipeline
{
  "description" : "convert pipeline",
  "processors" : [
    {
      "convert": {
        "field": "topic_id",
        "type": "integer"
      }
    },
    {
      "convert": {
        "field": "user_id",
        "type": "integer",
        "ignore_missing": true
      }
    }
  ]
}
```

4. Reindex with pipeline
```
POST _reindex
{
  "source": {
    "index": "source-index-1"
  },
  "dest": {
    "index": "source-index",
    "pipeline": "my_pipeline"
  }
}
```

5. Check new index
```
GET source-index
```

6. Remove an extra index
```
DELETE source-index
```