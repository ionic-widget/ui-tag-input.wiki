## ui-tag-input

Tag Input for Ionic in Angular.

Inspired by [ngTagsInput](https://github.com/mbenford/ngTagsInput), however it does not work well in Ionic, therefore, ui-tag-input.

## Get Started

### Installation

1. Install via bower

    `bower install --save ui-tag-input`

2. Add `jQuery.js` and `tagInput.js` into `index.html`

    ```javascript
    <script src="lib/jquery/dist/jquery.min.js"></script>
    <script src="lib/ionic/js/ionic.bundle.js"></script>
    ...
    <script src="lib/ui-tag-input/tagInput.min.js"></script>
    ```

3. Import tagInput.sccs into `scss/ionic.app.scss`

    ```sass
    @import "www/lib/ionic/scss/ionic";
    @import "www/lib/ui-tag-input/tagInput";
    ```

    and run `grunt` to compile `sass`

