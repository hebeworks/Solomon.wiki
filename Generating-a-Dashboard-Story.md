To assist developers, we are planning to create a library of code generators for Solomon components. The first of these will use blueprints to generate the essential scaffolding for a new Story.

##Generating a Story
To create a new Story for use in the Solomon Dashboard, open your terminal or command prompt, `cd` to the directory containing your clone of Solomon, and execute the relevant command for the type of Story you wish to create.

###Basic Story
You'll generate a Basic Story in most instances, as these are fully configurable. To generate a Basic Story, execute:

`ember generate story-basic [your-story-name]`

>**Important Note**: as Ember components, all Basic Story names must contain at least one hyphen.

Once executed, all the files for your Basic Story will be generated as follows:

* `/app/components/stories/complete/your-story-name/component.js` - the controller for your Story, add any and all JavaScript here. The generated file contains basic scaffolding to get you going.
* `/app/components/stories/complete/your-story-name/template.hbs` - the template for your Story, add all of your markup and use [{{handlebars}}](http://guides.emberjs.com/v1.10.0/templates/handlebars-basics/) to bind data from your controller. Basic markup is included in the generated file to get you started.
* `/app/styles/components/stories/_your-story-name.scss` - a [[Sass partial | working-with-styles]] for you to add your story-specific styles.

###RAG Tile
A RAG Tile is a preconfigured 1x1 Story intended to display data in a standardised way and with colour associations dependant on the displayed data (Red, Amber, Green). To generate a RAG Tile, execute:

`ember generate story-rag-tile [your-story-name]`

>**Important Note**: as Ember components, all RAG Tile names must contain at least one hyphen.

Once executed, all the files for your RAG Tile will be generated as follows:

* `/app/components/stories/complete/your-story-name/component.js` - the controller for your Story, add any and all JavaScript here. The generated file contains basic scaffolding to get you going.

##Destroying a Story
Should you wish to delete a Story that you've generated you can `cd` into the directory containing your clone of Solomon and execute the following command:

`ember destroy my-story-name`

>**Important Note**: you should use `ember destroy` with care because the action cannot be undone.

##Other generators
Run `ember help generate` in terminal or command prompt for more details about other code generators in Ember. 