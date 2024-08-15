# Approach

We want the user to be able to add icon shapes, about icons shapes:
 - There will be a shape available to display icons.

 - There will be a list a icons to choose from (it will be stored as static assets, below public or something like that, not included in the bundle "js" deployed as external resource.

 - About the Icon shape it will contain two properties:
    - The url to the icon itself (we will map it to a friendly name).
    - The size of the icon (t-shirt sizes): XS, S, M, L, XL

 - Additional we will create an interface and an array containing the list of icons avaiable (url, name, list of names to search for, list of categories).

About UI, once you drop an icon if you double click on it (or via properties) you can choose the icon from a given list (more on details).

# Details

## Icon list

Icons will store as static assets, but we need to be able to have a list of icons, and a way to group them by categories (not to be implemented on first instance), and a set of synonyms (e.g. a combobox can have many search terms: 'combobox', 'dropdown').

We will create the following data structure:

```ts
// TODO: not sure if it will be /public
const BASE_ICONS_URL = "/";

// TODO Decide list of categories (just 4/5)
type Category = 'IT' | 'business' | 'Ecommerce';

interface IconInfo {
   name : string;
   filename: string;
   searchTerms : string[];
   categories : Category[];
}
```

Then we can define a list of icons (right now we will define a reduced set of 5 icons to get started), ask @deletidev for this icons and where to obtain them, or initially extract the SVG from our own application (all the sample are from there, but copy them to a public folder).

```ts
const IconCollection : IconInfo[] = [
   {name: "New", filename="new.svg", searchTerms: ["new", "white page", "start"], categories: ["IT"]}, 
   {name: "Open", filename: "open.svg",searchTerms: ["open", "folder", "load"], categories: ["IT"]}, 
   {name: "Save", filename: "save.svg",searchTerms: ["save", "disk", "store"], categories: ["IT"]}, 
   {name: "Export", filename: "export.svg",searchTerms: ["export", "upload"], categories: ["IT"]},
   {name: "Undo", filename: "undo.svg",searchTerms: ["undo"], categories: ["IT"]},    
   {name: "Redo", filename: "redo.svg",searchTerms: ["redo"], categories: ["IT"]},    
   {name: "Delete", filename: "delete.svg",searchTerms: ["delete", "remove", "erase", "bin", "trashcan"], categories: ["IT"]},    
   {name: "Zoom out", filename: "zoomout.svg",searchTerms: ["zoom", "zoom out", "magnifier"], categories: ["IT"]},    
   {name: "Zoom in", filename: "zoomin.svg",searchTerms: ["zoom", "zoom in", "magnifier"], categories: ["IT"]},    
   {name: "About", filename: "about.svg",searchTerms: ["about", "group", "people"], categories: ["IT"]},    
]
```

# Model

About the Shape model we will add to optional `OtherProps`:

_./src/core/model/index.ts_

```diff
+ type IconSize = "XS"| "S" | "M" | "L" | "XL"; 

export interface OtherProps {
  stroke?: string;
  backgroundColor?: string;
+ icon?: IconInfo;
+ iconSize? : IconSize;
}

export interface ShapeModel {
  id: string;
  x: number;
  y: number;
  width: number;
  height: number;
  type: ShapeType;
  allowsInlineEdition: boolean;
  hasLateralTransformer: boolean;
  editType?: EditType;
  text?: string;
  otherProps?: OtherProps;
}
```
