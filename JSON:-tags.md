`tags.json` contains an array of tag objects. They can coincidentally have the same id as the actual tag they're describing, but Flexwalker uses the actual `tag` attribute to build the tag. `ids` should be unique.

## tag Object
This contains all of the information needed to build a tag.
```JSON
{
    "id": "mynav",
    "tag": "nav",
    "attr": {
        "id": "actualtagid",
        "class": [
            "myfirstclass",
            "mysecondclass"
        ],
        "data-whatever": "foo"
    },
    "content": {
        "open": "<p>This content will be displayed just after opening this tag.</p>",
        "close": "<p>This is displayed just before closing this tag</p>"
    }
}
```
* `id` is the internal Flexwalker id used to find this tag. It is not applied to the tag as an attribute
* `tag` is the tag to use, without the angle brackets
* `attr` is an array of key/value pairs containing attributes to add to this tag. All are strings with one exception, `class`, which should be an array of strings (this is done to stay consistent with what WP_Walker_Nav expects
* `content` allows you to add HTML just after opening or just before closing this tag.