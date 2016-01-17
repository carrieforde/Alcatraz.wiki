Among the awesome tools that WordPress includes for building themes is the template hierarchy system. When a page is being requested there is almost always a main query that is done to retrieve the contents of that page, and this main query is used by WordPress to determine which template file in the theme to use. An excellent visual representation of how this works can be found [here](https://developer.wordpress.org/files/2014/10/template-hierarchy.png).

When an archive page like the default posts page is being requested the template file used will be `archive.php`, if it exists. If the archive page is for a custom post type then `archive-post-type.php` will be used if it exists, otherwise `archive.php` will be used. Similarly, when a single post or page is being requested the template file used will be either `single.php` or `page.php`, and naturally `single-post-type.php` will get used for single pages for posts of a custom type.

This system is great as it allows us to completely override the template used in specific situations with fine grain control, and anytime we want to completely override the template for the entire page we should add new top level templates like these, but what about times when you just want to customize part of the page? In these situations we have another tool at our disposal: `get_template_part()`.

The function `get_template_part()` is super powerful. You pass it a relative path and an optional flag for some condition, and it will first look in the current theme for a matching template and then look in a parent theme if one exists. For Alcatraz, we are using this function inside all of our top level templates to build the main content area of the page, and we point it to `content-*.php` templates inside the `/template-parts/` directory, and we always pass it the post type as our flag:

```php
<?php get_template_part( 'template-parts/content-single', get_post_type() ); ?>
```

This example is from `single.php`. The first argument passed to `get_template_part()` is the template we want to use if the flag doesn't match anything more specific, in this case `content-single.php`. If we are displaying the single page for a post with a custom type of 'event', the template that would match first would be `content-single-event.php`, then if that doesn't exist `content-single.php` will get used.

Here is the example from `acrhive.php`:

```php
<?php get_template_part( 'template-parts/content', get_post_type() ); ?>
```

It's almost the same, except we are looking for templates like `content-post-type.php` and falling back to `content.php`. With this system you can think of both the `content-*.php` and `content-single-*.php` templates as being responsible for outputting the complete `<article>` element for the post or page, with `content-*.php` being used for archives (where multiple `<article>` elements are on a single page) and `content-single-*.php` being used for single post pages (with a single main `<article>` element).

By using `get_template_part()` and passing it the post type we are essentially adding another level of hierarchy to the default WordPress template hierarchy, and this allows us to do more focused overrides of only parts of the page. Using the `content-*.php` templates is ideal when you have something like an 'event' custom post type and you want to always include a location and time for events on your events archive page, and using the `content-single-*.php` templates is ideal for when you want to include the location and time and maybe a map on the single event pages.

One important use case that templates are not ideal for is when you want to add some custom content across multiple page types on your site, like on all archive pages or all single pages, or all pages of all kinds. If you tried to add content to multiple pages that are using different templates like this, you'd end up defining your content across multiple files. This is where the [theme hooks](https://github.com/carrieforde/Alcatraz/wiki/Theme-Hooks) come in. You can add any content to any of the theme hooks and use simple conditionals to determine which types of pages the content should output on. In this way, the theme hooks are optimal for outputting custom content across a variety of page types, while overriding the content templates or even the top level page templates is ideal for adding custom content in specific situations.