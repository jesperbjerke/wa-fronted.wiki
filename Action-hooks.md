### PHP
* **wa_fronted_inited** runs upon plugin initialization, before the options array has been set
* **wa_fronted_after_init** runs after the options array has been set (passes complete JSON encoded options as argument)
* **wa_fronted_before_scripts** runs before plugin has registered all its scripts and styles (passes complete JSON encoded options as argument)
* **wa_fronted_after_scripts** runs after plugin has registered all its scripts and styles (passes complete JSON encoded options as argument)
* **wa_fronted_save** runs after regular save function (passes $data as argument)
* **wa_fronted_autosave** runs after regular autosave function (passes $data and $autosave_post_id as argument)
* **wa_fronted_toolbar** runs when bottom toolbar renders (before ending `</div>`) (passes complete JSON encoded options as argument)
* **wa_fronted_settings_form** runs within the settings modal form element (passes complete JSON encoded options as argument)
* **wa_fronted_settings_modal_footer** runs when settings modal footer renders (the container where the update button is, still inside the settings form element) (passes complete options array as argument)
* **wa_fronted_settings_form_save** runs after the post has been updated with the new values but before user has been redirected to the new permalink

### Javascript
> The javascript action hooks functions very similarly to their native PHP counterparts. Only difference is that these functions resides within the `wa_fronted` object, so to call the `add_action` function, you type like so: `wa_fronted.add_action('action_name', function);`

* **on_init** runs within the wa_fronted.initialize function
* **on_bind** runs within the wa_fronted.bind function
* **on_tinymce_setup** runs within the `setup` function of TinyMCE, passes 3 arguments, TinyMCE editor object, current editor options and full options object
* **on_setup_editor** if the option `native` is false, this action will run instead of the regular editor setup, passes 3 arguments, jQuery object of editor container, current editor options and full options object
* **shortcode_action_{shortcode base}** if you've added your shortcode base to `shortcode_actions`, this action will be called instead of showing the shortcode edit input
* **acf_refresh_contents** called when acf contents have been refreshed. This is useful if you need to reinitialize something, like a google map. Passes 2 arguments, editor jQuery object and editor options.

*I'll try to add hooks where I see it could be useful, but if you are missing one, please post an issue requesting it*