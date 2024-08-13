First of all, remember to create the git branch by referring to the #issue assigned in its name. Example: *feature/#148-create-star-basic-shape*

### 1. Create the .svg of your figure and place it in the /public/ folder
[public](https://github.com/Lemoncode/quickmock/tree/main/public)

![image](https://github.com/user-attachments/assets/33a456f6-194e-477c-997e-fb66b2629b9d)

Normally you will find the .svg in the description of your issue, this element allows the figure can be listed in the shape containers.

You will have to be careful where you place the file, as each subfolder corresponds to a different shapes gallery.

### 2. Let's make the new figure visible in the gallery

Now we will navigate to the `gallery-data` of our target container and update the collection with the new .svg

[src/pods/basic-shapes-gallery/basic-gallery-data/index.ts](https://github.com/Lemoncode/quickmock/blob/main/src/pods/basic-shapes-gallery/basic-gallery-data/index.ts)

````ts
export const mockBasicShapesCollection: ItemInfo[] = [
	{ thumbnailSrc: '/shapes/rectangle.svg', type: 'rectangle' },
	{ thumbnailSrc: '/shapes/diamond.svg', type: 'diamond' },
	{ thumbnailSrc: '/shapes/line.svg', type: 'line' },
	{ thumbnailSrc: '/shapes/star.svg', type: 'star' }, // New
];
````
Wow!

![image](https://github.com/user-attachments/assets/a307f997-4f1c-401d-b3dd-f09205faf6bf)

### 3. Locate your shape destination and Create the main component

You can take the following examples as a guide: [src/common/components](https://github.com/Lemoncode/quickmock/tree/main/src/common/components)

![image](https://github.com/user-attachments/assets/2e3d6431-a3e6-4ada-9910-2aedd70ffe5d)

Right now, the shapes are divided thematically. In our example case, we want to add a **"star"** shape so we should place the main component under the *front-basic-shapes* folder but this could change depending on the nature of the shape.

In the issue description you will find an *"approximation"* of the code, which at least, will make the shape be displayed on the screen. Be careful! You will have to adapt this code so that the shape responds correctly to the transformations or logic requested in the issue.

### 4. Add the new ShapeType in core model

We need to define the type of the new figure and we will do so from: [src/core/model/index.ts](https://github.com/Lemoncode/quickmock/blob/main/src/core/model/index.ts)

````ts
export type ShapeType =
	| 'combobox'
	| 'input'
	| 'button'
	| 'checkbox'
	| 'textarea'
	| 'star'; // New
````

### 5. Update the getDefaultSizeFromShape function in the Canvas Model for your new shape
[src/pods/canvas/canvas.model.ts](https://github.com/Lemoncode/quickmock/blob/main/src/pods/canvas/canvas.model.ts)

![image](https://github.com/user-attachments/assets/890ca3a3-d443-4378-9f5f-6f659e4c6039)

To do this you will have to update and export the function in your main component before, and to keep your code clean you should ideally add it to the respective barrel.

### 6. Create the Renderer for your new shape`
[src/pods/canvas/shape-renderer](https://github.com/Lemoncode/quickmock/tree/main/src/pods/canvas/shape-renderer)

You can take the following renderers as a starting point, but remember that there may be shapes that require more values, for example if they need the `text` prop. 

Then remember to add it to the corresponding `barrel`.

### 7. Update the renderShapeComponent function
[src/pods/canvas/shape-renderer/index.tsx](https://github.com/Lemoncode/quickmock/blob/main/src/pods/canvas/shape-renderer/index.tsx)

Finally import the new render you just created and place it in the main renderShapeComponent function like this:

![image](https://github.com/user-attachments/assets/6a0a1290-ce3f-4a6d-893b-3b723f95a90d)

With this you should be able to drag the new figure from the component gallery to the main canvas. But this is just the beginning, you'll need to adjust the code to make the figure respond correctly.

![render-star-shape](https://github.com/user-attachments/assets/b9854490-c8a9-4230-95f5-888684c30786)