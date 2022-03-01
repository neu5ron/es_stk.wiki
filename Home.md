
# Comparing ES_STK Analyzer to Elastic's match_only_text data type

## Background
As of Elastic 7.14 there was a new text data type released called [`match_only_text`](https://www.elastic.co/guide/en/elasticsearch/reference/master/text.html#match-only-text-field-type).
This was referenced in the blog https://www.elastic.co/blog/save-10-percent-disk-space-on-your-logging-datasets-with-match-only-text
This was supposed to be used as a logging use case for case insensitivity and a sort of "contains" like query.

I have tested this match_only_text data type for accuracy and the following are the results.

## Results
If accuracy and case insensitivity is a necessity for your use case within Elastic, then `match_only_text` is not recommended.
Additionally, if finding special characters are necessary, this data type causes issues.

Searching using the match_only_text datatype is efficient and useful for when doing a case insensitive "contains" like query. However, if there is any need for something like "starts with" or "ends with" or you need to do a contains like query followed by any other characters - then this data type is not useful.


I have loaded 6 examples of data (you can use later on). I am testing on one of the values which is  `C:\Users\test\rundll32.exe $`

I expect to find this result using the following logic (in human form) of:
- contains `rundll32.exe`
- followed by a `$`

Which would look like the following query within elastic  
`*rundll32.exe*$`

After converting this query into an actual elastic query on the fields loaded in the data the query looks like this:  
`cli.text:"*rundll32.exe*\$"`  
Here all the results from this search. 6 matches when there should be only 1:

![image](https://user-images.githubusercontent.com/6351842/156248849-44770c79-038d-4b63-97fc-9feaa7f599e9.png)

Note:I used the field `cli` but it can literally any field ECS or not is besides the point. As long as the mappings (match_only_text) are applied.


Using the custom analyzer within this repo, the following search returns 1 match as we would expect:  
`cli.security:*rundll32.exe*\$`

![image](https://user-images.githubusercontent.com/6351842/156262542-2e820dc0-167b-4b05-94de-71d5c9fe7a97.png)



## Testing Yourself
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

test examples from above:

- `cli.security:*rundll32.exe*\$`
  
  which returns a single result as expected

- `cli.text:"*rundll32.exe*\$"`

  which returns 6 results, NOT as expected



