#### `inc`
This part of the settings.php file is used to load any Pressgang includes or 'add-ons' from the `pressgang/inc` directory. These are reusable features that are commonly part of Wordpress sites. 

#### `addthis`
This include is for adding http://www.addthis.com/ sharing buttons to the Wordpress site. It adds an AddThis section to the Wordpress Customizer (see codex - https://codex.wordpress.org/Theme_Customization_API) for entering the addthis ID for the site, and includes an `[addthis]` shortcode.  
See [inc/addthis.php](https://github.com/benedict-w/pressgang/blob/master/inc/addthis.php)

#### `admin-logo`
Replaces the Wordpress logo on the admin screen with the theme logo.  
See [inc/admin-logo.php](https://github.com/benedict-w/pressgang/blob/master/inc/admin-logo.php)

#### `breadcrumb`
Builds a Wordpress breadcrumb, whcih can be rendered in the twig templates using `{{ breadcrumb() }}`  
See [inc/breadcrumb.php](https://github.com/benedict-w/pressgang/blob/master/inc/breadcrumb.php)

#### `customizer`
See [inc/customizer.php](https://github.com/benedict-w/pressgang/blob/master/inc/customizer.php)
 
 #### `emojicons`
 Get rid of the emojicon bumpf added in Wordpress 4.2 https://codex.wordpress.org/Emoji.  
See [inc/emojicons.php](https://github.com/benedict-w/pressgang/blob/master/inc/emojicons.php)
 
 #### `google-analytics`
 Include google analtyics tracking on the site, when the user has added their GoogleAnalyticsID in the Wordpress Customizer.  
 See
 [inc/google-analytics.php](https://github.com/benedict-w/pressgang/blob/master/inc/google-analytics.php)
 
#### `opengraph`
Add [OpenGraph](http://ogp.me/) meta-tags to the site <head>.  
See
[inc/opengraph.php](https://github.com/benedict-w/pressgang/blob/master/inc/opengraph.php)

 #### `permalinks`
Similify the theme's asset permalink structure with the following rewrites:
```php
style.css => wp-content/themes/{$theme_name}/style.css
css/(.*) => wp-content/themes/{$theme_name}/css/$1
js/(.*) => wp-content/themes/{$theme_name}/js/$1
img/(.*) => wp-content/themes/{$theme_name}/img/$1
fonts/(.*) => wp-content/themes/{$theme_name}/fonts/$1
plugins/(.*) => wp-content/plugins/$1
```

See [inc/permalinks.php](https://github.com/benedict-w/pressgang/blob/master/inc/permalinks.php)

#### `sitemap`
Add a sitemap.xml file to the site.  
See [inc/sitemap.php](https://github.com/benedict-w/pressgang/blob/master/inc/sitemap.php)

#### `title`
Builds more intelligent titles for Wordpress pages.  
See
[inc/title.php](https://github.com/benedict-w/pressgang/blob/master/inc/title.php)

