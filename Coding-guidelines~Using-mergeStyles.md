We are adopting the [mergeStyles](https://github.com/microsoft/fluentui/blob/c3347c67d24f8c51fa9a10377ee64413fac34fb4/packages/merge-styles/README.md) pattern/package from fluent as our standard for applying formatting to components. There are many perf benefits as well as consolidating to a single theming system. We will start by creating all new components using the system and as we touch older components we can move those styles as well. No new components should be created using SCSS.

If you're looking for examples, check out [CardboardListItem.styles.ts](https://github.com/microsoft/iot-cardboard-js/blob/0bd91ec0389febca2af40dcd592ab0ad9152d107/src/Components/CardboardList/CardboardListItem.styles.ts) or [PanelForms.styles.ts](https://github.com/microsoft/iot-cardboard-js/blob/0bd91ec0389febca2af40dcd592ab0ad9152d107/src/Components/ADT3DSceneBuilder/Internal/Shared/PanelForms.styles.ts) to get started.

We'll pull examples from CardboardListItem.styles.ts for our discussion here.
First you'll notice that these are functions that return objects. They return `IStyle` objects which have properties for every css style that exists. If you read about what mergeStyles does, it essentially returns an object with classNames that you can pass into the `className` property of any component.
You'll also see that you can define a function that returns a specific type of style for a given fluent control (ex: `IButtonStyles`). You could just as easily define an interface like this for our custom components but we haven't taken that step quite yet. 

Let's break down what's in the custom styles here.

```ts
const classPrefix = 'cardboard-list-item';
const classNames = {
    checkbox: `${classPrefix}-checkbox`,
    endIcon: `${classPrefix}-end-icon`,
    icon: `${classPrefix}-icon`,
    menuIcon: `${classPrefix}-menu-icon`,
    textContainer: `${classPrefix}-text-container`,
    primaryText: `${classPrefix}-primary-text`,
    secondaryText: `${classPrefix}-secondary-text`
};
export const getStyles = memoizeFunction((theme: Theme) => {
    const ellipseStyles = {
        overflow: 'hidden',
        whiteSpace: 'nowrap',
        textOverflow: 'ellipsis'
    };
    return mergeStyleSets({
        checkbox: [classNames.checkbox, { marginRight: 8 } as IStyle],
        endIcon: [classNames.endIcon, { marginLeft: 8 } as IStyle],
        icon: [
            classNames.icon,
            {
                marginRight: 8,
                fontSize: StyleConstants.icons.size16
            } as IStyle
        ],
        menuIcon: [classNames.menuIcon, { opacity: 0 } as IStyle],
        textContainer: [
            classNames.textContainer,
            {
                display: 'flex',
                flexDirection: 'column',
                flexGrow: 1,
                overflow: 'hidden',
                textAlign: 'start'
            } as IStyle
        ],
        primaryText: [
            classNames.primaryText,
            {
                color: theme.palette.black,
                fontSize: FontSizes.size14,
                ...ellipseStyles
            } as IStyle
        ],
        secondaryText: [
            classNames.secondaryText,
            {
                color: theme.palette.neutralSecondary,
                fontSize: FontSizes.size12,
                ...ellipseStyles
            } as IStyle
        ]
    });
});
``` 

First, you'll notice at the top we have a `classPrefix`, this is the name of our component. It should have no spaces and should be all lower case. Our naming convention could be a single word or multiple words separated by - (ex: `cardboard-list-item`). The `classPrefix` is mostly so that we can easily update all the static class names in one spot.

Next, you'll see the `classPrefix` is used by the `classNames` object. This object is static and is used to define the static class names in css so that they can be overridden by partners or consumers. Note: once the library ships, these should not be updated without notification to those consumers. The reason these are handy is because mergeStyles does some logic when it runs to generate dynamic class names that look something like 'textContainer-353' and the '353' part changes all the time. This is for performance reasons but it means that consumers don't get a consistent handle to use on their side to override so we use these static values to give them the option.

Third, we see the actual style function. Notice that we memoize this function so that it does not get recreated on every render loop. You only need to make it a function if you are passing in the theme (or other props). It's perfectly valid to have it be a const.

Example:

```ts
export const formStyles = mergeStyleSets({mystyle:{width:100})
```
```
export const getStyles = memoizeFunction((theme: Theme) => {
    return mergeStyleSets({
        checkbox: [classNames.checkbox, { marginRight: 8 } as IStyle],
    })
});
```
Since we don't yet define interfaces for the return types, when we want a new style/class, you can simply add that property to the object and define it's styles. One thing to notes is that you can't nest objects here. They have to just be a single level. But you _can_ still use selectors for any class by using the `selectors` property (which is deprecated) OR by simply using the corresponding property name. 

```ts
icon: [
    classNames.icon,
    {
        marginRight: 8,
        fontSize: StyleConstants.icons.size16,
        '& :hover': { color: 'red' }
    } as IStyle
]
```

Now, you'll notice that each object has been cast `as IStyle` this helps gives you intellisense since the `mergeStyles` function doesn't know the type of object you're giving it. Alternatively, you could define an interface for your styles object and each property would be of type `IStyle`, then it will automatically figure that out for you. 

Example
```ts
export interface ICardStyles {
    /**
     * Style set for Card Frame
     */
    root: IStyle;
    /**
     * Style set for card title more(View More) button
     */
    cardTitleActionButton: IStyle;
}
```

The next thing you might notice is that each property is actually an array. So this is where things get interesting. You can either pass the IStyle directly to the property OR you can pass an Array of things. If you pass a string, that is used as the class name we defined earlier with the `classNames` object. If you pass multiple objects then they get combined. You can see a complex example of this notation in the Fluent UI code base for the [Pivot control](https://github.com/microsoft/fluentui/blob/3dbb57b1e6940df2d4039f61a35d961bcb8560c3/packages/react/src/components/Pivot/Pivot.styles.ts). For our purposes, we will always pass the name and an object. Note: you would mostly want to use the additional objects to conditionally style something based on the props passed in.


### Consumption
So once we define the styles, how do we use them? We call the function we exported from our `.styles` file and give it the theme if needed.
Then you just use it like you would a class name from SCSS by passing it to the component using the `className` prop. This prop is available on both native DOM elements as well as Fluent controls.

```jsx
const theme = useTheme();
const customStyles = getStyles(theme);
return (
    <>
      <div
        className={customStyles.primaryText}
        title={textPrimary}
      >
        My content
      </div>
   </>
);
```
