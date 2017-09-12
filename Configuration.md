zoiaTable is highly configurable and has many configuration options which may be customized.

| Parameter     | Description                         | Default  |
|:-------------:|-------------------------------------|:--------:|
| limit         | Items per page to display           | 10       |
| maxPages      | Maximum items in pagination         | 7        |
| html          | HTML templates (see below)          |          |
| lang          | Language variables (see below)      |          |
| sort          | Sorting options (see below)         |          |
| loadOnStart   | Load data when plugin is called     | true     |
| onLoad        | Function called when data is loaded | {}       |
| fields        | Data processing (see below)         | {}       |

## HTML templates

HTML templates are used to display loading spinner, pagination etc.

* **spinnerHTML** (display spinner when table data is loading from server)
```html
<div style="width:40px;height:40px;background-color:#333;-webkit-animation:sk-rotateplane 1.2s infinite ease-in-out;animation: sk-rotateplane 1.2s infinite ease-in-out;margin: auto;position: absolute;top:0;left:0;bottom:0;right:0"></div>
```

* **spinnerWrapCSS** (additional CSS code for spinner)
```css
background:white;
position:absolute;opacity:0.6;
```

* **headCSS** (additional CSS code)
```css
@-webkit-keyframes sk-rotateplane{0%{-webkit-transform:perspective(120px)}50%{-webkit-transform:perspective(120px) rotateY(180deg)}100%{-webkit-transform:perspective(120px) rotateY(180deg) rotateX(180deg)}}@keyframes sk-rotateplane{0%{transform:perspective(120px) rotateX(0deg) rotateY(0deg);-webkit-transform:perspective(120px) rotateX(0deg) rotateY(0deg)}50%{transform:perspective(120px) rotateX(-180.1deg) rotateY(0deg);-webkit-transform:perspective(120px) rotateX(-180.1deg) rotateY(0deg)}100%{transform:perspective(120px) rotateX(-180deg) rotateY(-179.9deg);-webkit-transform:perspective(120px) rotateX(-180deg) rotateY(-179.9deg)}}
```

* **listWrapStartHTML** (pagination wrap start)
```html
<ul class="za-pagination" za-margin>
```

* **listWrapEndHTML** (pagination wrap end)
```html
</ul>
```

* **itemPagePrevHTML** (pagination "previous" item)
```html
<li><a href="#"><a class="zoia-page {elementId}PaginationLink" data-page="{page}"><span za-pagination-previous></span></a></li>
```

* **itemPageNextHTML** (pagination "next" item)
```html
<li><a href="#"><a class="zoia-page {elementId}PaginationLink" data-page="{page}"><span za-pagination-next></span></a></li>
```

* **itemPageHTML** (pagination "page" item)
```html
<li><a class="zoia-page {elementId}PaginationLink" data-page="{page}">{page}</a></li>
```

* **itemPageDotsHTML** (pagination "dots" item)
```html
<li class="za-disabled"><span>...</span></li>
```

* **arrowDown** (arrow down to display sorting direction)
```html
&nbsp;&#x25BC;
```

* **arrowUp** (arrow up to display sorting direction)
```html
&nbsp;&#x25B2;
```

* **errorHTML** (HTML code to display if any error is occured)
```html
<tr><td colspan="100%">{error}</td></tr>
```

## Language variables

You may customize language variables according to your needs.

* **error** (error message)

```
Could not load data from server. Please try to refresh page in a few moments.
```

* **noitems** (when there are no items in table)

```
No items to display
```

## Sorting options

When needed, you may set the default field for sorting. The corresponding arrow will be displayed right to the sorted column. For example:

```javascript
sort: {
   field: 'username', // Sorting field
   direction: 'asc' // asc or desc
}
```

## Data Processing

You need to describe the fields which will be processed in `fields` hash.

```javascript
fields: {
    fieldname: { // Field name to process
        sortable: true, // Is this a sortable field?
        process: (id, item, value) => { // Function to process value
            return value;
        }
    },
    ...
}
```