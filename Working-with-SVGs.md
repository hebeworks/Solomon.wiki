We want Solomon to look sharp at all pixel densities (e.g. Retina) and so we use SVG files whenever it's practical to do so.

In many cases, SVGs are used in Solomon as icons and require hover states. If the icon is included as a background image then CSS cannot be used to achieve the hover state and additional code would usually be added to the markup as a work around. To avoid bloated markup slowing page loading speeds we are using [Grunticon](http://www.grunticon.com) to lazy load SVG files instead. 

##Using Grunticon
###Storing your images
The key to using Grunticon is storing your SVG files in the right location. For Solomon this is: /public/assets/img/svg/embed.
###Running Grunticon
Grunticon should be run each time you add a new SVG to the folder listed above. To run Grunticon open terminal or command prompt, `cd` to the directory containing your clone of Solomon and execute the following command:
* `grunt svg`

This command grabs your SVG files and transforms them into data URIs, injects them into a stylesheet and assigns classnames using a predetermined patters. For example, if you have an SVG called my-icon.svg, once Grunticon has finished its work it can be added to your markup as `class="svg-my-icon"` wherever you want the SVG to appear. 
###Manipulating with CSS
By default Grunticon will add an SVG as background images. By appending `data-grunticon-embed` to the classname in your markup, however, you can use target your SVG with CSS. For example, using `<class="svg-my-icon" data-grunticon-embed></>` would allow you to target `.svg-my-icon` and manipulate that element's style.
###Fallback images
Grunticon also creates PNG fallback images for use with browsers that don't like SVGs.  
###Configuring Grunticon
For configuration options, check Gruntfile.js.
###Further reading
See the [Grunticon documentation](http://www.grunticon.com) for more support.

[[Return to Documentation|documentation]]