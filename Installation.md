To run zoiaTable, you will need to include the following strings in your HTML code:

```html
<script src="jquery.min.js" type="text/javascript"></script>
<script src="jquery.zoiaTable.min.js" type="text/javascript"></script>
```

That's it. Now you can use the zoiaTable as you usually do for any jQuery plugin:

```javascript
$('#table1').zoiaTable({
    url: '/data/source',
    limit: 5,
    fields: {
        ...
    }
});
```