Solomon uses the [Google Charts JavaScript library](https://developers.google.com/chart/) to display graphs within stories.

The library is already loaded into Solomon for you (in the future this will likely be a configuration option that must be enabled to load in the library). You can refer to the Google Charts documentation for detailed steps on how to add a chart to Solomon but there are some common settings that can help you to get started.

###Setting up a typical chart Story
The most common instance of a chart we've used so far in Solomon is a line or column chart within a 2x2 Story. With a header and footer that allows 290px width and 224px height for the chart. So in your chart settings, configure it with those dimensions to fill the space available:

    var options = {
        width: 290px,
        height: 224px
    };

Those dimensions contain everything within the chart. But you can also configure the area that the graph itself fills (excluding the labels, titles etc). We typically use these settings:

    var options = {
        chartArea: {
            width: '85%',
            height: '80%',
            left: '10%',
            top: '5%'
        }
    };

This gives the chart room to display any axis labels you might have.

We also apply common styles to all charts across Solomon. To make sure your chart picks these styles up, add the `cpn-google-chart` attribute to the element you're appending the chart to, like so:

    <div cpn-google-chart id="my-google-chart"></div>

Obviously, each chart is different, but this gives a nice starting point to quickly add a chart to Solomon and then configure as required.

[[Return to Documentation|documentation]]