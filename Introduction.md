To start off, include `ui.taginput` into your controller. 

`angular.module('app.controllers', ['ui.taginput'])`

Simply include `<tag-input ui-tag-input-id="demo"></tag-input>` into your `.html` file. `ui-tag-input-id` is **required**. It is the handle id for the `tag-input`, that you will use it for accessing and configuring the `tag-input`.

For example:

```html
<tag-input ui-tag-input-id="email"></tag-input>
```

```javascript
angular.controller('AppCtrl', function($scope, tagInputConfig) {
    var tagInput = tagInputConfig.getTagInput('email');

    //configure tagInput
    tagInput.config('maxTags', 5)
            .config('icon', "ion-email")
            .config('placeholder', "Email address")
            .config('addOnSpace', true);

    //event listener
    tagInput.on('onTagAdded', function(tag){
        console.log('Tag added:');
        console.log(tag);
    });
    tagInput.on('onTagRemoved', function(tag){
        console.log('Tag removed:');
        console.log(tag);
    });
    
    //accessing the tags
    var tags = tagInput.getTags();
    
    //accessing the text
    var text = tagInput.text();
});
```

Similarly, you can set the options within the `<tag-input>` tag.

For example:

```html
<tag-input ui-tag-input-id="email" 
           max-tags="5"
           icon="ion-email"
           placeholder="Email address"
           add-on-space="true">
</tag-input>
```