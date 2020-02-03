1. find the index-pattern id's
```
GET .kibana/_search
{
  "_source": [
    "index-pattern.title"
  ],
  "query": {
    "term": {
      "type": "index-pattern"
    }
  }
}
```
2. You can check data
```
GET .kibana/doc/{_id}
```
3. Send a POST query with new data in the "fields" field
```
POST .kibana/doc/{_id}
{
  "type": "index-pattern",
  "index-pattern": {
    "title": "...",
    "timeFieldName": "...",
    "fields": """[{...},{...}]"""
  }
}
```