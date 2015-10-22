An extension can be anything from an extra formatting button in the editor toolbar included with a theme, to a full-fledged WordPress plugin adding extensive functionality to Fronted. The core philosophy of Fronted is to make it developer friendly and as extendable as possible, check out the filters and hooks wiki pages.

## Examples:

* [Extending the editor toolbar](#extending-the-editor-toolbar)
* [Adding a field to the settings modal](#adding-a-field-to-the-settings-modal)


***

###Extending the editor toolbar
> This example will demonstrate how to add a custom button to the regular editor toolbar.

First off we need to tell the editor that the button should exist. To do this, add a filter to the hook `toolbar_buttons` and add your button name to the array. Preferably bound to when Fronted initializes or run binding functions.

````javascript
wa_fronted.add_action('on_init', function(){
    wa_fronted.add_filter('toolbar_buttons', function(buttons, options){
        return buttons.push('myButton');
     });
});
````

Next we need to create a TinyMCE plugin. Below is a simple example, more about TinyMCE plugins and custom buttons can be found in the WordPress documentation.

````javascript
tinymce.PluginManager.add( 'myPlugin', function( editor ) {
	editor.addButton('myButton', {
		tooltip : wa_fronted.i18n('This is my button'),
		text    : '!',
		onclick : function() {
                    alert('yaay!');
		}
	});
});
````

And  then we add it to the array of plugins to be loaded in the editor through a filter.

````javascript
wa_fronted.add_action('on_init', function(){
    wa_fronted.add_filter('toolbar_buttons', function(buttons, options){
        return buttons.push('myButton');
     });

    wa_fronted.add_filter('editor_plugins', function(plugins, options){
         plugins.push('myPlugin');
         return plugins;
     });
});
````

***

###Adding a field to the settings modal
> This example will demonstrate how to add an input field to the form of the settings modal

First, add an action hook to the wa_fronted_settings_form hook.

````php
<?php add_action( 'wa_fronted_settings_form', 'my_form_fields' ); ?>
````

Next, create the field rendering function.

````php
<?php function my_form_fields( $options ){ ?>
    <div class="fieldgroup">
        <label for="my_form_field">This is my form field</label>
        <input type="text" name="my_form_field" id="my_form_field" value="yaaaay">
    </div>
<?php } ?>
````

Cool, so now we have an extra field in the settings modal. But Fronted doesnt know how to save this new field, so we'll have to handle the save event. Lets add it to a post meta field.

````php
<?php 
     add_action( 'wa_fronted_settings_form_save', 'my_form_fields_save' );
    function my_form_fields_save(){
         $post_id = $_POST['wa_fronted_post_id'];
          if(isset($_POST['my_form_field']){
               update_post_meta( $post_id, 'my_form_field', $_POST['my_form_field']);
          }
    }
?>
````

And voilà you've enabled a new settings field!