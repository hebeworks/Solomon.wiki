We use the SCSS syntax of [Sass](http://sass-lang.com) to build our CSS.

###Watching for changes
Providing you have run `ember serve` from your terminal or command prompt, changes to any .scss files will be detected automatically and the CSS compiled for you.

###Styling Solomon
Our aim is to keep our styles as generic and reusable as possible. Wherever we can, we take parts of the Dashboard and create components whose styles can easily be reused. So instead of writing the same styles for something that already exists, simply applying the correct markup will utilise the existing styles. Of course, this isn’t applicable in every situation and so there will be some areas where it doesn’t make sense to have a generic component. In this case, we style our elements using more specific hooks.

For most instances, we use custom HTML attributes to style the Dashboard, instead of classes. This has the benefit of reducing specificity and preventing style clashes through name-spacing. The Dashboard is currently being refactored and so there will be some areas where styles are still applied through classes until they have been updated. Also, SVGs generated and applied through [[Grunticon|Working-with-SVGs]] utilise classes.

###Styling with attributes
As mentioned above, the Dashboard styles are either generic, reusable components or more specific instances. The HTML attributes we use for this take the following form:

`[scope]-[block][_element]=“[modifier]”`

Here, `[scope]` is a required prefix which determines the scope of the attribute: whether it’s a generic component or a specific instance. If the attribute is for a generic component, then the prefix would be `cpn`. And if it’s a specific instance, the prefix would be `spc`. This prefixing of the attributes prevents potential conflicts with other HTML attributes.

The name of the component - `[block]` - should then be determined by following the basic principles of [BEM](https://en.bem.info/). For those unfamiliar with BEM, the aim is to make the relationship between the different elements of a component obvious, along with any variations thereof. So, say we have a search component:

    <div cpn-search>
      <input cpn-search_input />
      <button cpn-search_button>Search</button>
    </div>

The `div` would be the ‘block’ in this instance (or parent, if you like) and the `input` and `button` would be the elements (or children) - `[_element]` - here denoted by the text following the underscore in the attribute. An underscore must only be used in this way, to define elements of a component.

The ‘M’ part of BEM stands for ‘modifier’. This is where variations of a component are defined. So, looking back at our search example, let’s say we wanted the input to be larger than the standard:

    <div cpn-search>
      <input cpn-search_input=“large” />
      <button cpn-search_button>Search</button>
    </div>

What we’re doing here is applying a modifier to the input by passing the value `large` into the `cpn-search_input` attribute.

###CSS attribute selectors
To use these attributes to apply our styles, all we do is use regular CSS attribute selectors:

    [cpn-search] {…}
    [cpn-search_input] {…}
    [cpn-seach_button] {…}

Those selectors will target our base (unmodified) components. So, what about our modified elements? They are styled still using the attribute selector, but this time we pass in the value we are using as a modifier:

    [cpn-search_input~=“large”] {…}

Notice the `~` before the value is passed in. This targets elements which have the specified value set on the attribute but, and this is crucial, not necessarily just that value. This allows us to pass in multiple modifiers, for example:

    <input cpn-search_input=“large dark”>

Would take styles from:

    [cpn-search_input~=“large”] {…}

and

    [cpn-search_input~=“dark”] {…}

If we didn’t use `~` and our selector was just:

    [cpn-search_input=“large’] {…}

this would not apply the styles from the dark modifier, as this selector is targeting elements with only  `large` as the attribute’s value.

This method applies in the majority of cases, however there are some instances where you would want to target only a certain value. Take a float component, which applies either left, right or none. You would never have more than one value so here we can construct our selector without `~`:

    [cpn-float=“left”] {…}

###Ready-made styles
Before making your own component and styles, check first if what you want doesn’t already exist. There are lots of prewritten components available. Similarly, the Dashboard utilises a Sass library called [Bourbon](http://bourbon.io/docs/). This comes with a myriad of Sass mixins, functions and more which you can use to apply styles without having to author them yourself.

###File structure
Just like with the styles, we like to keep our Sass file structure as organised as possible. You’ll find the Sass files inside ‘app/styles’ Styles are split into their own partials so that each Sass file generally holds the styles for only one thing. Generic components have their own partials and can be found inside the ‘cpn’ folder. And specific styles go in more specific partials. For example, when a story is generated it gets its own partial, inside ‘components/stories’. There are other partials for certain parts of the Dashboard and others still for app-wide styles. Should you need to add your own partial, make sure you import it into 'app.scss' in the relevant section. Again, things will be updated during the refactor.

[[Return to Documentation|documentation]]