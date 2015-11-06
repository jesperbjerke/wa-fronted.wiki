These are options that can be used in the `wa_fronted_options` filter. Defaults can be set both in the top level of the array and per post type.

* **init_on_load** (optional, bool): `true` (default, editing will be enabled on page load), `false` (a button in admin bar will be added where editing can be enabled)
* **auto_configure** (optional, bool): `true` (default, Automatic config of `post_content`, `post_title` and `post_thumbnail` if no settings are set, requires editable contents to be in a wrapping container with class `hentry` like `<article class="hentry"><h1 class="entry-title"></h1><div class="entry-content"></entry-content></article>`), `false` (do not auto configure)
* **native** (optional, bool): `true` (default, setup the native editor), `false` (utilize the do_action function instead)
* **direction** (optional, string): `ltr` (default, left-to-right reading direction), `rtl` (right-to-left reading direction)
* **container** (required, string): selector of wrapping element of what you want to edit. Can be any valid jQuery selector string
* **field_type** (required, string): `post_content`, `post_title`, `post_thumbnail` (note that if you don't use the_post_thumbnail() function, the image has to have the class 'attachment-post-thumbnail'), `acf_{FIELD ID}` / `acf_sub_{SUBFIELD ID}` (if set and **toolbar** is not specified, **toolbar** will set itself based on what field it is), `woo_{WooCommerce field}`(see [[supported woocommerce fields|Supported fields]]), `meta_{custom field type}`(see [[supported fields|Supported fields]]), `option`
* **permission** (optional, string): `logged-in` (enable to all logged in users), `default` (default, enabled if user has capability *edit_posts*), `{USER ROLE}` (enable to specific user role), `{boolean}` (permission logic can be handled by theme/plugin by passing true/false), `cap_{capability}` (enable to users with capability)
* **post_id** (optional, int): Insert post id to override the `global $post` variable. If used in combination with `acf_{FIELD ID}`, note that it can also be set to *options / taxonomies / users / etc*
* **toolbar** (optional, mixed bool/string): `full` (default, all buttons), `false` (do not show toolbar), `comma-separated string` (`bold`, `italic`, `underline`, `anchor`, `header1`, `header2`, `quote`, `unorderedlist`, `orderedlist`, `justifyLeft`, `justifyCenter`, `justifyRight`, `renderShortcode`)
* **media_upload** (optional, mixed bool/string): `true` (default, will allow user to insert/upload media to the editable area), `false` (disable media upload), `only` (constrain the editable area to only edit media. ie; no text, no toolbar)
* **shortcodes** (optional, bool): `false` (default, do not show shortcode render button and editin), `true`
* **image_size** (optional, string): any registered image size (only applicable if **field_type** is `post_thumbnail` and you want another image size than WP default, which is `post-thumbnail`)
* **output** (optional, string): alue to retrieve from `get_field()` to output as a dot separated string representing the traversing of value array, ie. for an image field that should output the thumbnail: `sizes.thumbnail` *(only applicable to ACF fields with complex output)*
* **output_to** (optional, array): *if not specified, the returned data after save/selection will be put directly into the container element* can also be an multidimensional array with multiple "selector"/"attr" pairs
```php
array(
	"selector" => (string) selector of element inside **container** to output content to. Can be any valid jQuery selector string,
	"attr"	=> (mixed bool/string) if output should be set to an attribute of **selector**, otherwise false or not set
)
```
* **paragraphs** (optional, bool): `true` (default, allow linebreaks/paragraphs when pressing the enter key), `false` (prevent enter key) 
* **validation** (optional, mixed bool/array): `false` (default, do not validate) [[see validation types|Validation types]]
```php
array(
	"type" => (string) validation type to check against,
	"compare" => (mixed) if needed, pass value to compare against
)
```
* **meta_key** (optional, string): if **field_type** is a custom field, set which meta_key to save to
* **values** (required if **meta_key** is `meta_select`, array): an array of arrays with values to populate the dropdown with
```php
array(
	array(
		"label"    => "Yes", // (string) label to show for the value in the dropdown
		"value"    => true,  // (mixed) the value to store to database when selected and insert to page
		"selected" => true   // (bool) set wether this value should be pre-selected
	),
	array(
		"label" => "No",
		"value" => false
	)
)
```
* **option_name** (required if **field_type** is `option`, string): name of option_name to save to in wp_options table