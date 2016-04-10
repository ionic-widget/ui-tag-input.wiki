## TagInput

TagInput is the `tag-input` instance that you can access, configure and modify.

To configure tag-input:
* [extendConfig](TagInput#extendConfig(config))
* [config](### TagInput#config(string))

To access or modify tags:
* [getTags](### TagInput#getTags())
* [pushTag](### TagInput#pushTags())
* [popTag](### TagInput#popTag())

To access or modify text:
* [text](#taginput#text(string))

To listen to event:
* [onTagAdded](### tagInput.on('onTagAdded', fn))
* [onTagRemoved](### tagInput.on('onTagRemoved', fn))

### TagInput#extendConfig(config)
Extend configuration of the tagInput using a config object. If just wish to modify one option of the tagInput, use [`config(string, value)`](### TagInput#config(string, value)).

### TagInput#config(string)
Get the configured value of the tagInput for the option. 

Eg: `var maxTags = tagInput.config('maxTags');`. 

For list of options can be used, see ...

### TagInput#config(string, value)
Set the value of the tagInput for the configuration option. 

Eg: `tagInput.config('maxTags', 5);`.


### TagInput#getTags()
Get an array of tags object for the tagInput.

Eg: `var tags = tagInput.getTags()`.

### TagInput#pushTag(tag)
Append the `tag` object to the tagInput. 

Eg: `tagInput.pushTag({email: lhtan93@gmail.com});`.


### TagInput#popTag()
Remove the last tag from the tagInput. 

Eg: `var tagRemoved = tagInput.popTag();`.


### TagInput#popTag(index)
Remove the tag at `index` from the tagInput. 

Eg: `var thirdTag = tagInput.popTag(3);`.


### TagInput#text() ###
Get the text of the tagInput. 

Eg: `var text = tagInput.text();`


### TagInput#text(string)
Set the text of the tagInput. 

Eg: `tagInput.text('random');`


### tagInput.on('onTagAdded', fn)
Called after the tag is added. Eg:
```javascript
tagInput.on('onTagAdded', function(tag){
   console.log('added');
   console.log(tag);
});
```
Call `tagInput.off('onTagAdded', fn)` to remove the listener.

### tagInput.on('onTagRemoved', fn)

Called after the tag is removed. Eg:
```javascript
tagInput.on('onTagRemoved', function(tag){
   console.log('removed');
   console.log(tag);
});
```
Call `tagInput.off('onTagRemoved', fn)` to remove the listener.