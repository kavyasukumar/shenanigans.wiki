Creating your first blueprint
====================================================

This step-by-step guide will walk you through creating a configurable [Bootstrap carousel](http://getbootstrap.com/javascript/#carousel) blueprint using [Middleman](http://middlemanapp.com')

## Requirements
Make sure you have `middleman` installed. If not run `gem install middleman` from the terminal.

## Initializing Project
1. Create an empty project repo.
2. Initialize a Middleman project by running ``` middleman init .``` from the project directory
3. Run ```bundle exec middleman``` to start the server.
4. Open [`http:\\localhost:4567`](http://localhost:4567) to make sure that the project has been initialized correctly.

## Adding bootstrap carousel
Now that we have a barebones middleman app running, let us add a bootstrap image carousel to it.

1. Include Bootstrap on the page
	
	In `source/layouts/layout.erb` file, add the following lines inside the `<head>` tag

	```html
	<!-- Bootstrap files -->
    <!-- Latest compiled and minified CSS -->
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.4/css/bootstrap.min.css">

    <!-- Optional theme -->
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.4/css/bootstrap-theme.min.css">

    <!-- Latest compiled and minified JavaScript -->
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.4/js/bootstrap.min.js"></script>
    ```
2. Add carousel markup
    
    Replace the existing markup in `source/index.html.erb` with the following.
   ```html
   	<script>
		var AUTOTUNE = <%=data.autotune.to_json %>;
	</script>
	<div id="blueprint-carousel" class="carousel slide">
	  <!-- Wrapper for slides -->
	  <div class="carousel-inner" role="listbox">
	  </div>

	  <!-- Controls -->
	  <a class="left carousel-control" href="#blueprint-carousel" role="button" data-slide="prev">
	    <span class="glyphicon glyphicon-chevron-left" aria-hidden="true"></span>
	    <span class="sr-only">Previous</span>
	  </a>
	  <a class="right carousel-control" href="#blueprint-carousel" role="button" data-slide="next">
	    <span class="glyphicon glyphicon-chevron-right" aria-hidden="true"></span>
	    <span class="sr-only">Next</span>
	  </a>
	</div>
	<%= javascript_include_tag  "slideshow" %>
 
  ```

3. Add javascript to insert the slides
	
	Create `slideshow.js` in `source/javascripts` folder.
	Add the following code to the file.

	```js
	(function ($) {
	  'use strict';

	  var slides;

	  var addSlides = function(){
	  	$.each(slides, function(i, item){
	  		var $itemDiv = $('<div>')
	  			.addClass('item');

	  		// set the first slide as active	
	  		if( i === 0){
	  			$itemDiv.addClass('active');
	  		}	

	  		$itemDiv.append($('<img>')
	  			.prop('src',item.src));

	  		if(item.caption){
	  			$itemDiv.append($('<div>')
	  				.addClass('carousel-caption')
	  				.html(item.caption));
	  		}
	  		$('.carousel-inner').append($itemDiv);
	  	});
	  };

	  $(document).ready(function () {
	    slides = AUTOTUNE.images;
	    addSlides();
	  });

	})(jQuery);
	```

4. Configure the project

	In `config.rb`, add the following lines

	```ruby
	set :layout, 'layout'
	set :vertical, data.autotune.theme
	```

	Change the build specific configiration section at the end of the file to the following

	```rb
	configure :build do
	   require 'uri'
	  uri = URI(data.autotune.base_url)
	  set :absolute_prefix, "#{uri.scheme}://#{uri.host}"

	  set :url_prefix, uri.path
	  set :http_prefix, data.autotune.base_url

	  activate :asset_hash
	  activate :minify_javascript
	  activate :minify_css
	end
	```

4. Add dummy data for testing

	Create a `data/autotune.json` file with the following content

	```json
	{
	  "title": "A sample slideshow",
	  "slug": "sample-slideshow",
	  "theme": "default",
	  "slides":[
		  {
		  	"image":"http://kavyasukumar.com/apps/imgSlider/img/before.jpg",
		  	"caption":"Evanston, IL at night."
		  },
		  {
		  	"image":"http://kavyasukumar.com/apps/imgSlider/img/after.jpg",
		  	"caption":"Evanston, IL in the morning."
		  }
	  ]
	}
	```

5. Run the middleman server with `bundle exec middleman` command. 
	
	You now have your configurable carousel running.

## Making the carousel a blueprint
For a blueprint to work in Autotune, it must contain [certain files](TODO Add link).

1. `autotune-config.json`
	Autotune uses this file to create project configuration we added in the autotune.json file. Read more about configuring this file [here](TODO add link)

	Add a `autotune-config.json` file in the project folder and copy the following into it.

	```json
	{
	  "name": "Carousel blueprint",
	  "description": "Blueprint for creating a bootstrap carousel.",
	  "instructions": "### Instructions\n Add as many images and captions as needed.",
	  "type": "app",
	  "tags": ["Example"],
	  "thumbnail": "thumbnail.jpg",
	  "authors": ["Kavya Sukumar <kavya.sukumar@voxmedia.com>"],
	  "form": {
	    "schema": {
	      "type": "object",
	      "properties": {
	        "images": {
	          "type": "array",
	          "title": "Images",
	          "items": {
	              "title":"<span class='label label-primary'>Image</span>",
	            "type": "object",
	            "minItems": 2,
	            "properties": {
	              "src": {
	                "title": "Image Url",
	                "type": "string",
	                "required": true
	              },
	              "caption": {
	                "title": "Caption (optional)",
	                "type": "string"
	              }
	            }
	          }
	        }
	      }
	    }
	  }
	}
	```

2. `autotune-build`
Create a `autotune-build` file at the project root and add the following lines

	```sh
	#!/bin/bash

	BUILD_COMMAND="bundle exec middleman build"
	INPUT_DATA=$(</dev/stdin)
	SAVE_DATA_TO=data/autotune.json

	echo "Saving autotune data to $SAVE_DATA_TO"
	mkdir -p `dirname $SAVE_DATA_TO`
	echo "$INPUT_DATA" > $SAVE_DATA_TO

	$BUILD_COMMAND
	```
3. `embed.txt.erb`
This is the embed code for projects created from the project. It is recommended that you use Pym.js to dynamically resize the iframe on content change.

	- Copy [`Pym.js`](http://blog.apps.npr.org/pym.js/dist/pym.min.js) to the `source/javascripts' folder.
	- Include the file in the index.html.erb file by adding this at the end of the file `<%= javascript_include_tag  "pym" %>`
	- Initialize Pym child in the slideshow javascript, by adding the following line 
		```js
		var pymChild = new pym.Child();
		```
	- Add ` pymChild.sendHeight();` to the end of addSlides function
Now you are erqady to cerate a embed code.
Add a `embed.txt.erb` file in the `source` folder. Copy the following lines to the file

	```erb
	<div data-analytics-class="embed" id="<%=data.autotune.slug %>__graphic"></div>
	<%=javascript_include_tag('pym') %>
	<script type="text/javascript">
	new pym.Parent('<%=data.autotune.slug %>__graphic', '<%=asset_url('/') %>', {xdomain: '.*\.voxmedia\.com'});
	</script>
	```
## Adding to Autotune
 - Commit changes to your project and push the changes to `master` branch of your repo.


