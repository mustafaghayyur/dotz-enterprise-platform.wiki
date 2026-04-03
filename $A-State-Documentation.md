The Frontend $A library has recently introuced its own state-management module. We can now manage all components and their cache some-what systematically. In this coument, we will outline its key components as developer's guide to effectively manage states/comonents with $A.


## DOM data-state-* attributes:

 - **data-state-key**: carries the identifier for a singular state record.

 - **data-state-component**: carries the name of the component. If component resides in a sub-dir of app/js/components/; then the component attribute value will be defined as: data-state-component="sub-dir|componentName".

 - **data-state-mapper-{*}**: all args to be passed to the fetch() call for defining fetch query will be added inidvodually as data-state-mapper-some-attr. They can be accessed in the fetch call as:

fetchSomeThingCall(mapper, containerId, componentName) {
 const component = $A.app.load(componentName, {appName});
 $A.query().search('tbl-key').find(mapper.someAttr, ...).... rest of the query definition.
}

- **data-state-initialize**: enum of ['true' | 'false' | 'decoy']. Where 'decoy' is used to partially define component dom in template files.

- **data-state-trigger**: defines the dom element as a trigger, and trigger attribute's value should carry the state-key-identifier.

- **data-state-fetch-file**: should carry fetch file suffix if different from 'Default'. Value of **'none'** is code for no fetch operation required, and app's default fetchDefault() call is made with component defined. See static/tasks/js/crud/fetchDefault.js {fetchDefault()}  function definition for further clarity.

- **data-state-tbl-key**: should carry the array of string values for tbl-keys this component is affected by. State updates will touch relevent components based on this array.