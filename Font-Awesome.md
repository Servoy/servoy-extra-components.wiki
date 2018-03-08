Used to show a font awesome icon.

# FontAwesome properties

The component has the following properties:

| Property   | Type          | Default       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| faclass | string | null | font awesome class of the icon to show |
| enabled | enabled | true | When false icon has disabled appearance and actions do not work |
| size | dimension | null | Component size |
| styleClass | styleclass | null | Additional style class(es) of the component |
| toolTipText | tagstring | null | Icon tooltip |
| visible| visible| true | When false component is not visible |

# FontAwesome label events

| Event | Params | Return       | Description
| :--------- |:--------------| :------------:| :-------------------------------------------------------------------|
| onActionMethodID| event:JSEvent | | Fired when you click the icon|
| onDoubleClickMethodID| event:JSEvent | | Fired when you double click the icon|
| onRightClickMethodID| event:JSEvent | | Fired when you right click the icon|