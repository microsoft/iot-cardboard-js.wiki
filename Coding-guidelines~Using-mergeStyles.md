We are adopting the [mergeStyles](https://www.npmjs.com/package/@fluentui/merge-styles) from fluent as our standard for applying formatting to components. There are many perf benefits as well as consolidating to a single theming system. We will start by creating all new components using the system and as we touch older components we can move those styles as well. No new components should be created using SCSS.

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

`export const formStyles = mergeStyleSets({mystyle:{width:100})`

