* `wa_fronted` - {Object} - Main reference
  * `options``- {Object} - All current options
  * `data` - {Object} - Holds temporary data
    * `editable_areas` - {array} - All current editable areas
    * `has_changes` - {bool} - If there has been any changes on the post
    * `has_errors` - {bool} - If post has any validation errors
    * `is_saving` - {bool} - If post is currently saving
  * `add_action` - {func} - Add action hook
  * `remove_action` - {func} - Remove action hook
  * `do_action` - {func} - Execute action hook
  * `add_filter` - {func} - Add filter hook
  * `remove_filter` - {func} - Remove filter hook
  * `apply_filters` - {func} - Execute filter hook
  * `trigger` - {func} _(instance, event)_ - Trigger custom Medium-Editor event
  * `save` - {func} - Save post
  * `show_save_button` - {func} - Shows save button
  * `show_loading_spinner` - {func} - Shows loading spinner
  * `hide_loading_spinner` - {func} - Hides loading spinner
  * `shortcode_from_attr` - {func} _(element)_ - Decodes shortcode from [data-shortcode] attribute on target element
  * `shortcode_to_html` - {func} _(shortcode, comments, callback)_ - Takes a shortcode and returns rendered html from it
  * `bind_shortcode_edit` - {func} _(editor)_ - Binds all shortcode wraps in editor to show edit button on hover
  * `show_shortcode_button` - {func} _(shortcode_wrap)_ - shows edit shortcode button
  * `hide_shortcode_button` - {func} - hide edit shortcode button
  * `getCaretPositionPx` - {func} - Returns pixel position of current caret position
  * `getSelectionText` - {func} - Returns currently selected text
  * `insertHtmlAtCaret` - {func} _(html, sel, range)_ - Inserts html at current caret position
  * `specific_output_to` - {func} _(this_editor, this_options, db_value, output_content)_ - Output to specific element or attribute
  * `replace_html` - {func} _(element, new_content)_ - Replaces selector or jQuery object with new content
  * `validate` - {func} _(this_editor, this_options)_ - Runs validation function and trigger tooltip if invalid
  * `i18n` - {func} _(string, arg1, arg2, ...)_ - Translates string if it exists, otherwise returns original