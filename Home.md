Gridlines for Tailwind CSS is a significant reworking of the spacing scale which affects many utilities. It is advised to use Gridlines on a new project.

## Why Gridlines?
Gridlines attempts to move design with Tailwind CSS from specifying spacing values in absolute units to specifying them as values relative to a single [absolute unit](#absolute-unit) which can be used as a controller for scaling. Your design's scaling can not only be adjusted for the [whole document](#base-grid-cell-size-configuration), but also on a [per-element](#unit) basis as well. This opens up the ability to scale a components size individually with one utility.

The tools that render websites are being used in increasingly diverse contexts, each with their own design requirements. Gridlines helps scale your design for applications that may be used in contexts where the user can be varying distances from the screen, such as a Smart Phone, Desktop Computer, or Smart TV.

## Absolute Unit
The core unit of Gridlines is the **Base Grid Cell Size**. You can think of this as the equivalent of the 1cm in centimetre graph paper. Changing this value scales your layout proportionally.

## Base Grid Cell Size Configuration
You can customize the base grid cell size by editing the `theme.base` value of your Tailwind config:

```js
// tailwind.config.js

module.exports = {
  theme: {
    base: '28px' // Changes the base grid cell size to 28px
  },
  // ...
}
```

You can make the base unit responsive using the breakpoint names defined in the `theme.screens` object as keys:

```js
// tailwind.config.js

module.exports = {
  theme: {
    base: {
      default: '20px', // Use a smaller grid cell size by default for smaller screens
      lg: '24px' // At the `lg` breakpoint, scale the grid size to 24px as these devices are probably held further away from the user
    }
  },
  // ...
}
```

## New Utilities
### Unit
- *See [unit documentation](Unit)*

Utility for controlling the grid cell size of an element.

### Gridlines
- *See [gridlines documentation](Gridlines)*

Overlay a grid to help visually aid the design process.

## Changed Utilities
Below is a list of utilities affected by the new spacing scale.

- Spacing
- Width / Max-Width / Min-Width
- Height / Max-Height / Min-Height
- Inset
- Translate
- Border Radius
- Border Width
- Ring Offset
- Ring Width
- Line Height / Leading
- Text Indent