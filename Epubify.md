type: POST

Example:

When using ebookMethod: links it will download the url of each request.

```json
{
    "data":{
	"language":"english"
    },
    "ebookMethod":"links",
    "bookID":"postmantest",
    "title":"hello",
    "contents":[
        {"url":"https://www.fanfiction.net/s/11972650/3/","dataSelector":"#storytextp"},
        {"url":"https://www.fanfiction.net/s/11972650/4/","dataSelector":"#storytextp"}
    ]
}
```

When using the traditional ebook method (providing text, not links) contents is an array of all chapters in the following form

```javascript
{
    "id": "Number",
    "title": "String",
    "data": "String"
}
```

For more information, see [epub-gen](https://github.com/cyrilis/epub-gen)