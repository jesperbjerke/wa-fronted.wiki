* `WA_Fronted` - {class} - Main class
  * `check_permission` - {protected func} _( $permission )_ - Checks permission with current users capabilities or role
  * `filter_shortcodes` - {public func} _( $content, $post_id = false, $field = false )_ - Wraps shortcodes in a div and html comment
  * `unfilter_shortcodes` - {protected func} _( $content )_ - Removes formatting created by filter_shortcodes
  * `wa_render_shortcode` - {public func} _($shortcode = false, $comments = false)_ - Renders a shortcode from either AJAX or paramenter and returns rendered html