The script below extracts the date from the index name and creates a new index with -1 appended. 
All data from metricbeat-2016.05.31 will be reindex into metricbeat-2016.05.31-1.

```
POST _reindex
{
  "source": {
    "index": "metricbeat-*"
  },
  "dest": {
    "index": "metricbeat"
  },
  "script": {
    "lang": "painless",
    "inline": "ctx._index = 'metricbeat-' + (ctx._index.substring('metricbeat-'.length(), ctx._index.length())) + '-1'"
  }
}
```