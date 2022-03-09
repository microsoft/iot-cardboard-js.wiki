# Using SVGs in Cardboard
There are three methods for using an SVG image in a React component.  The recommended pattern is to use the Fluent UI [Image](https://developer.microsoft.com/en-us/fluentui#/controls/web/image) component. Refer to the [Svg Test Story](https://github.com/microsoft/iot-cardboard-js/tree/main/src/Components/TestStories/SvgTest.stories.tsx) component for usage details.  

Example:

```tsx
import { ReactComponent as AccessRestrictedComponent } from '../../Resources/Static/accessRestricted.svg';
import Error from '../../Resources/Static/error.svg';

const SvgTest = () => {
  return (
    // Fluent UI <Image /> component
    <Image src={Error} height={100} /> // Recommended
    
    // HTML <img/> tag
    <img src={Error} style={{ height: 100, width: 100 }} />
    
    // Direct react component
    <AccessRestrictedComponent />
  );
};
```