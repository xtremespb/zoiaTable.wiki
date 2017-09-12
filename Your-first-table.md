To get started, you will need a HTML table like this:

```html
<table id="table1">
    <thead>
        <tr>
            <th id="table1ID"></th>
            <th id="table1_name">Name</th>
            <th id="table1_email">E-mail</th>
            <th id="table1_status">Status</th>
        </tr>
    </thead>
    <tbody>
    </tbody>
</table>
```

**Please note**: the table ID ("table1" in the example above) is used as the _prefix_ to match the table items like columns, pagination or search field. The very first column ("table1ID") is used to display checkboxes and may be missing when not needed. All other columns which will be getting values from server need to be prefixed as "prefix_fieldname", e.g. "table1_name" in the example above.