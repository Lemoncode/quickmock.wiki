# QuickMock wiki

## Handling text in React Konva

We can see all the text properties in Konva in its [documentation](https://konvajs.org/api/Konva.Text.html).

### Centering text

If we need to work with the alignment of the text we can use the align property which can be: **left**, **center**, or **right**.

`align="center"`

![center-text-konva](https://github.com/user-attachments/assets/d11801f2-2f27-4c31-8c92-1648cd0a7eb0)

### Clipping text

When the text no longer fit in our component we will use the ellipsis property: Can be true or false. Default is false.

If Konva Text config is set to:
* `ellipsis={true}`
* and `wrap="none"`

then it will add "..." to the end

![text-ellipsis](https://github.com/user-attachments/assets/e5333a60-f0ad-408f-9372-d0b39fed7d36)


_Both examples can be found in component: [button-shape.tsx](https://github.com/Lemoncode/quickmock/blob/main/src/common/components/front-components/button-shape.tsx)_

## Roadmap

### Community preview

- Landing Page

- About Us

- Adjust size and proportions to a reference

- Basic Shapes

- Rich Shapes

- Other Shapes

- Inline Multiline Editing

- Table Component

- Richer and More Specific Properties Panel for Some Shapes

- Image Component

- Icon Component

### Version 0.9

- More Shapes


- Multiple Selection

- Copy-Paste from Clipboard

### Version 1.0

- Accessible
