Gridlines supports the [first-party container queries plugin](https://github.com/tailwindlabs/tailwindcss-container-queries), `@tailwindcss/container-queries`, which launched with Tailwind CSS v3.2.

We replace the named container sizes with our fractions-based scale from 1 to 100, including half and quarter denominators. We also include the screen breakpoints defined in your config.

**Note:** Container size queries do not currently support CSS variables, which are foundational to this library. As such, we only support container queries on the default `base` value, and none of the breakpoints you may have defined.