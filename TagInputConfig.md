## TagInputConfig

Configures TagInput.

Example:
```javascript
var tagInput = TagInputConfig.getTagInput('email');
tagInput.config('placeholder', 'email address here');
```

or

```html
<tag-input ui-tag-input-id="email" placeholder="email address here"></tag-input>
```

Name | Type | Description | Defaults to
---|---|---|---
displayProperty | String | Property to be rendered as the tag label. | 'value'
keyProperty | String | Property to be used as a unique identifier for the tag. | 'value'
minTags | Number | Sets minTags validation error key if the number of tags added is less than minTags. | 0
maxTags | Number | Sets maxTags validation error key if the number of tags added is greater than maxTags. | Number.MAX_SAFE_INTEGER
allowMoreThanMaxTags | Number | Set this flag to `false` to disable the input if the number of tags reached `maxTags` | true
placeholder | String | Placeholder text for the control. | ''
icon | String | [Ionicons](http://ionicons.com) class name for the icon at the front of the tag input box, setting '' indicates no icon | ''
addOnEnter | Boolean | Flag indicating that a new tag will be added on pressing the ENTER key. | true
addOnSpace | Boolean | Flag indicating that a new tag will be added on pressing the SPACE key. | false
addOnComma | Boolean | Flag indicating that a new tag will be added on pressing the COMMA key. | true
addOnBlur | Boolean | Flag indicating that a new tag will be added when the input field loses focus. | true
allowedTagsPattern | String | Regular expression that determines whether a new tag is valid. | '.+'
enableEditingLastTag | Boolean | Flag indicating that the last tag will be moved back into the new tag input box instead of being removed when the backspace key is pressed and the input box is empty. | false