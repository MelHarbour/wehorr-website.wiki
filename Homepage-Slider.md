The homepage banner uses some custom HTML, interacting with [Nivo Slider](https://github.com/Codeinwp/Nivo-Slider-jQuery). It requires some quite precisely coded HTML to function properly. This HTML is contained in a custom field on the homepage, called 'Content'. It is edited from within Wordpress.

# Images

These need to be placed within the appropriate `div` as follows:

```html
<div class="theme-default">
  <div id="slider" class="nivoSlider">
    <!-- Insert images here -->
  </div>
</div>
```

Each image needs to have a `title` attribute that precisely corresponds to the `id` attribute of a corresponding caption (but without the `#`):

```html
<img src="/wp-content/uploads/2019/07/slider-bestofbritish.jpg" title="#caption1421">
```

# Captions

These are placed direction following the above image block, and should conform to the following pattern:

```html
<div id="caption1421" class="nivo-html-caption">
  <div class="captioncontent-container heading-red"><h1>Best of British &amp; beyond</h1>
    <p><em>The Race attracts crews from across the UK and beyond.<br/>
    Over 3,000 women come to race, from Olympic Champions to the very best beginners.</em></p>
  </div>
</div>
```

# Gotchas

In order to work correctly, the Wordpress filter that adds in automatic line breaks needs to be turned off for the custom field. This is accomplished by temporarily turning it off in the homepage template (`home.php`):

```php
remove_filter('acf_the_content', 'wpautop');
the_field('content');
add_filter('acf_the_content', 'wpautop');
```