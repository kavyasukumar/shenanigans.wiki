How to create a blueprint
=========================
A blueprint can be thought of as a parameterized project template stored in a git repository. 

When a blueprint is added to Autotune, Autotune clones the git repo and allows the users create projects from the blueprint and plug in data.

## Getting started
To create a blueprint, create a github repository. Make sure that your Autotune setup has read privileges to your blueprint repository.

## Required files
For Autotune to recognize a repo as a blueprint, it must contain the following files in addition to its own code

- ### `autotune-config.json`
	
	This JSON file provides important metadata about your blueprint to Autotune including title, description, thumbnail image and the inputs required by your blueprint.

	The JSON specifed in the `form` attribute of this file is used to generate an HTML input form using [AlapacaJS](http://alpacajs.org/docs/api/forms.html). Read more [here](TODO add link).

- ### `autotune-build.config`
	
	This file tells Autotune how to build your blueprint project. It also makes the project configuration data available to your blueprint's template.

	Example: Here is a sample build file for a [Middleman](http://middlemanapp.com) project. Here the configuration is saved to `data/autotune.json` file so that the blueprints can access it via `data.autotune`

	```sh
	BUILD_COMMAND="bundle exec middleman build"
	INPUT_DATA=$(</dev/stdin)
	SAVE_DATA_TO=data/autotune.json

	echo "Saving autotune data to $SAVE_DATA_TO"
	mkdir -p `dirname $SAVE_DATA_TO`
	echo "$INPUT_DATA" > $SAVE_DATA_TO

	$BUILD_COMMAND
	```
- ### `embed.txt`
	
	The blueprint, when built, should have the embed code for the blueprint at embed.txt url.

	Example: This `embed.txt.erb` file uses [`Pym.js`](http://blog.apps.npr.org/pym.js/) to embed the project in an iframe

	```erb
	<div id="<%=data.autotune.slug %>__graphic"></div>
	<%=javascript_include_tag('pym') %>
	<script type="text/javascript">
		new pym.Parent('<%=data.autotune.slug %>__graphic', '<%=asset_url('/') %>');
	</script>
	```

## Example
A step-by-step guide to creating a blueprint is available [here](TODO add link).
## Supported languages

Autotune, in its current version, supports blueprints written in ruby.

[Python](https://github.com/voxmedia/autotune/issues/55) and [NodeJs](https://github.com/voxmedia/autotune/issues/56) blueprint support are on the backlog.