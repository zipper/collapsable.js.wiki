## Basic usage

```html
<div class="collapsable collapsable-basic">
  <h4 class="ca-control">Basic collapsable box</h4>
  <div class="ca-box">
    <p>Lorem ipsum dolor sit amet, consectetur ...</p>
  </div>
</div>

<div id="ca-1" class="collapsable collapsable-basic">
  <h4 class="ca-control"><a href="#ca-1">Basic collapsable box 2</a></h4>
  <div class="ca-box">
    <p>Nulla sit amet euismod nulla. Nunc ...</p>
  </div>
</div>
```

```javascript
$('.collapsable-basic').collapsable();
```