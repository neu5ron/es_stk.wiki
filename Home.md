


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
              "security_new_test": {
                "type": "text",
                "analyzer": "es_stk_analyzer",
                "norms": false,
                "index_options": "docs"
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
POST /_bulk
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
{ "index" : { "_index": "es_stk_test"} }
{"cli": """rund1132.exe $   -exec       a bypass ^T^e^S^t  """}
{ "index" : { "_index": "es_stk_test"} }
{"cli": """rund1132.exe $"""}
```

4. Verify mappings applied
```
GET /es_stk_test/_mapping
```

5. Start searching after creating index pattern in Kibana.
Make sure to use lucene and not KQL, because with the tests KQL will just cause too many errors and confusion with characters.

some good examples to test:

- `cli.security:*rundll32.exe*\$`
  
  which returns a single result as expected

![image](https://user-images.githubusercontent.com/6351842/156249067-c3acc9a8-4a13-4a79-828a-0af2ab7aa55a.png)

- `cli.text:"*rundll32.exe*\$"`

  which returns 6 results, NOT as expected

![image](https://user-images.githubusercontent.com/6351842/156248849-44770c79-038d-4b63-97fc-9feaa7f599e9.png)
