# `wp-dropdown`

A drop-in replacement for select elements. This element has variadic slotting

## Options

Attribute | Description
----------|------------
`default_value` | default value of the select

## State

State | Description
----------|------------
`selected_value` | currently selected value of the component
`menu_el` | element container of the slot
`menu_items` | the slotted children array 

## Events

Event | Description
----------|------------
`wp-dropdown-change` | fires when dropdown is changed

## `wp-dropdown-item`

### Options

Attribute | Description
----------|------------
`value` | value of the select item