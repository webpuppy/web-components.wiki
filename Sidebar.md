# `wp-sidebar`

## Properties
Attribute | Description
----------|------------
`icon_url` | string of image url for left hand side icon
`title` | string for the header nav title
`fixed` | boolean controlling fixed position on DOM
`prefix_href` | optional string to make the href of the logo corner of nav


## Internal State Properties
Property | Description
---------|----------
`is_open` | boolean state controller burger state if applicable on mobile menus
`burger` | HTMLElement for the burger which appears below certain viewport
`nav_items` | HTMLElement[] containing the slotted children

**This Element has Variadic Slotting**