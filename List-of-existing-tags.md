[Home](https://github.com/noemenend/Nodepop/wiki)

### List of Advertisements
    Result: List of existing advertisement tags, group by tag name which will be one of these {work,lifestyle,mobile,motor} and number of advertisements that belongs to each tag.

**URL** : /api/v1/advertisements/tags

**Method**: GET

#### Example:
`http://http://localhost:3000/api/v1/advertisements/tags`

```JSON
{"success":true,
"result":[{"tag":"lifestyle",
"advertisements":8},
{"tag":"mobile",
"advertisements":2},
{"tag":"motor",
"advertisements":2},
{"tag":"work",
"advertisements":6}]}
```

