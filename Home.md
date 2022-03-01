


# Comparing ES_STK Analyzer to Elastic's match_only_text data type
1. Go to Kibana Dev Tools
2. Create index mappings (only need to do once)
```
POST /_template/es_stk_test_template
{
  "order" : 10,
  "index_patterns": [
    "*es_stk_test*"
  ],
  "settings": {
    "analysis": {
      "analyzer": {
        "es_stk_analyzer": {
          "type": "custom",
          "char_filter": [ "whitespace_no_way" ],
          "filter": [ "lowercase", "trim" ],
          "tokenizer": "keyword"
        }
      },
      "char_filter": {
        "whitespace_no_way": {
          "type": "pattern_replace",
          "pattern": "(\\s)+",
          "replacement": "$1"
        }
      },  
      "filter" : {
        "path_hierarchy_pattern_filter": {
          "type" : "pattern_capture",
          "preserve_original": true,
          "patterns": [
            "((?:[^\\\\]*\\\\)*)(.*)",
            "((?:[^/]*/)*)(.*)"
          ]
        }
      },  
      "tokenizer": {
        "path_tokenizer": {
          "type": "path_hierarchy",
          "delimiter": "\\"
        }
      }
    }
  },
  "mappings": { 
    "dynamic_templates": [
      {
        "strings": {
          "match_mapping_type": "string",
          "mapping": {
            "ignore_above": 32000,
            "type": "keyword",
            "fields": {
              "security": {
                "type": "text",
                "analyzer": "es_stk_analyzer"
              },
              "text": {
                "type": "match_only_text"
              }
            }
          }
        }
      }
    ]
  }
}
```
3. Create some test data
```
POST _bulk
{ "index" : { "_index": "es_stk_test"} }
{"cli": """C:\Users\test\rundll32.exe   -exec       a bypass ^T^e^S^t  """}
{ "index" : { "_index": "es_stk_test"} }
{"cli": """C:\Users\test\rundll32.exe"""}
{ "index" : { "_index": "es_stk_test"} }
{"cli": """rundll32.exe   -exec       a bypass ^T^e^S^t  """}
{ "index" : { "_index": "es_stk_test"} }
{"cli": """C:\Users\test\rundll32.exe $  -exec       a bypass ^T^e^S^t  """}
{ "index" : { "_index": "es_stk_test"} }
{"cli": """C:\Users\test\rundll32.exe $"""}
{ "index" : { "_index": "es_stk_test"} }
{"cli": """rundll32.exe $   -exec       a bypass ^T^e^S^t  """}
```

4. Verify mappings applied
```
GET /es_stk_test/_mapping
```

5. Start searching after creating index pattern in Kibana.
Make sure to use lucene and not KQL, because with the tests KQL will just cause too many errors and confusion with characters.

some good examples to test:

- `cli.security:*rundll32.exe*\ \$`
  
  which returns a single result as expected

![image](https://user-images.githubusercontent.com/6351842/156248892-357eb37a-d2b6-43ee-8a34-04052126f865.png)

- `cli.text:"*rundll32.exe*\ \$"`

  which returns 6 results, NOT as expected

![image](https://user-images.githubusercontent.com/6351842/156248849-44770c79-038d-4b63-97fc-9feaa7f599e9.png)
