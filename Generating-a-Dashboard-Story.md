To assist developers, we are planning to create a library of code generators for Solomon components. The first of these will use a blueprint to generate the essential scaffolding for a new Story.

##Generating a Dashboard Story
To create a new Story for use in the Solomon Dashboard, open your terminal or command prompt, `cd` to the directory containing your clone of Solomon, and execute:

`ember generate story-basic your-story-name`

>**Important Note**: as Ember components, all Story names must contain at least one hyphen.

Once executed, all the files for your Story will be generated as follows:

* `/app/components/stories/complete/your-story-name/component.js` - the controller for your Story, add any and all JavaScript here. The generated file contains basic scaffolding to get you going.
* `/app/components/stories/complete/your-story-name/template.hbs` - the template for your Story, add all of your markup and use [{{handlebars}}](http://guides.emberjs.com/v1.10.0/templates/handlebars-basics/) to bind data from your controller. Basic markup is included in the generated file to get you started.
* `/app/styles/components/stories/_your-story-name.scss` - a stylesheet for your Story that can be [[edited using SASS | working-with-sass]].

##Destroying a Story
Should you wish to delete a Story that you've generated you can `cd` into the directory containing your clone of Solomon and execute the following command:

`ember destroy my-story-name`

>**Important Note**: you should use `ember destroy` with care because the action cannot be undone.

##Other generators
Run `ember help generate` in terminal or command prompt for more details about other code generators in Ember. 