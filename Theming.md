Onagre theme can be configured in `$XDG_CONFIG_HOME/onagre/theme.scss`. 

A `.scss` extension is used for configuration in order to get syntax highlighting, but only a small subset of scss is supported along with some custom properties prefixed with `--`. 

There are no selector each class must respect the predefined nesting order. 

## Properties

- `--exit-unfocused`
  - Type: `bool`
  - Description: exit Onagre when it loose focus
- `--font-family`
  - Type: `String`
  - Description: Define the container font family
- `--icon-theme`
  - Type: `String`
  - Description: Define icon theme
- `--icon-size`
  - Type: `Integer` or `pixel value`
  - Description: Define icon theme



## Reference

### `.onagre`

- **Description:**  the main container containing global configurations.


- **Allowed properties:** `--exit-unfocused`, `--font-family`, `--icon-theme`, `--icon-size`, 
`font-size`, `width`, `height`, `background`, `color`, `border-color`, `border-radius`, 
`border-width`, `padding`, `padding-left/right/top/bottom`.


- **Inner classes:** `.container`

### `.container`
- **Description:**  the theme root. 


- **Allowed properties:** `background`, `color`, `border-color`, `border-radius`, `border-width`, 
`padding`, `padding-left/right/top/bottom`.


- **Inner classes:** `.rows`,  `.search`

### `.search`

- **Description:**  styling for the search bar.


- **Allowed properties:** `background`, `color`, `border-color`, `border-radius`, `border-width`, `padding`, `padding-left/right/top/bottom`, `--spacing`, `--width`, `--height`, `--align-x`, `--align-y`.


- **Inner classes:** `.input`, `.plugin-hint`.

### `.input`

- **Description:**  styling for the search input.


- **Allowed properties:** `background`, `color`, `border-color`, `border-radius`, `border-width`, `padding`, `padding-left/right/top/bottom`, `--width`, `--height`, `--align-x`, `--align-y`, `--text-width`, `--selection-color`, `--placeholder-color`, `font-size`.

### `.plugin-hint`

- **Description:**  set a custom style for text matching plugin regexes.


- **Allowed properties:** `background`, `color`, `border-color`, `border-radius`, `border-width`, `padding`, `padding-left/right/top/bottom`, `--width`, `--height`, `--align-x`, `--align-y`, `font-size`.


### `.rows`

- **Description:**  styling for the search result container.


- **Allowed properties:** `background`, `color`, `border-color`, `border-radius`, `border-width`, `padding`, `padding-left/right/top/bottom`, `--width`, `--height`.


- **Inner classes:** `.row-selected`, `.row`

### `.row`, `.row-selected`

- **Description:**  styling for search result rows.

- **Allowed properties:** `background`, `color`, `border-color`, `border-radius`, `border-width`, `padding`, `padding-left/right/top/bottom`, `--width`, `--height`
  `align-x`,  `align-y`, `--spacing`.

- **Inner classes:** `.title`, `.description`, `.icon`, `.category-icon`.

### `.title`, `.description`

- **Description:**  styling for title and description.

- **Allowed properties:** `background`, `color`, `border-color`, `border-radius`, `border-width`, `padding`, `padding-left/right/top/bottom`, `--width`, `--height`
  `align-x`,  `align-y`, `font-size`.

### `.icon`, `.category-icon`
 
- **Description:**  styling for icons and category icons, note that icon will be renderd
  only if `--icon-theme` is defined. If `.category-icon` is not defined
  only main icons will be rendered.

- **Allowed properties:** `background`, `color`, `border-color`, `border-radius`, `border-width`, `padding`, `padding-left/right/top/bottom`, `--width`, `--height`
  `align-x`,  `align-y`, `--width`, `--height`, `--icon-size`.

### `.scrollable`

- **Description:**  styling for the scrollbar.

- **Allowed properties:** `background`, `border-color`, `border-radius`, `border-width`, `width`, `margin`.

- **Inner classes:** `.scroller`

### `.scroller`

- **Description:**  styling for the scroller.

- **Allowed properties:** `color`, `border-color`, `border-radius`, `border-width`, `width`.





## Properties

## Example