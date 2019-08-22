The homepage banner uses some custom HTML, interacting with [Nivo Slider](https://github.com/Codeinwp/Nivo-Slider-jQuery). It requires some quite precisely coded HTML to function properly.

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
<img src="/wp-content/uploads/2019/08/slider-water-with8-edit2.jpg" title="#caption411">
```

# Captions