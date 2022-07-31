# `wp-dropdown`

A drop-in replacement for select elements. This element has variadic slotting

Attribute | Description
----------|------------
`default_value` | default value of the select


State | Description
----------|------------
`selected_value` | currently selected value of the component
`menu_el` | element container of the slot
`menu_items` | the slotted children array 

Event | Description
----------|------------
`wp-dropdown-change` | fires when dropdown is changed

## `wp-dropdown-item`

Attribute | Description
----------|------------
`value` | value of the select item