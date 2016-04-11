`ui-tag-input` uses [SASS](https://github.com/sass/sass) for styling, which would be installed by default if you use the Ionic boilerplate.

To style the `tagInput`, the following variables are available:

* $tag_color
* $tag_text_color
* $tag_input_background_color
* $tag_input_text_color
* $tag_input_icon_color

The variable should be self-explanatory.
The example of modifying the variable:

```sass

$tag_color: #444;
$tag_text_color: #ffc900;
$tag_input_background_color: #886aea;
$tag_input_icon_color: #ef473a;
$tag_input_text_color: #33cd5f;

@import "www/ui-tag-input/tagInput";

```