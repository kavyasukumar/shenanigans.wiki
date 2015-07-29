For creating embed.txt, we highly recommend using [Pym.js](http://blog.apps.npr.org/pym.js/), a Javascript library for responsively embedding iframes.

Here are a few easy ways to use Pym.Js to add functionality to your embedded projects.

## Responsive embed
The following is a simple `embed.txt.erb` for your blueprint that makes the embed responsive.
```html
<div data-analytics-class="embed" data-analytics-viewport="autotune" id="<%=data.autotune.slug %>__graphic"></div>
<%=javascript_include_tag('pym') %>
<script type="text/javascript">
	new pym.Parent('<%=data.autotune.slug %>__graphic', '<%=asset_url('/') %>', {xdomain: '.*\.voxmedia\.com'});
</script>
```
> Make sure that the file is saved as `embed.txt.erb`
> Change the xdomain parameter to your domain

In the blueprint's javascript add this
```js
var pymChild = pym.Child();
```

Anytime you add or remove content to the blueprint's DOM, send the new height to the parent page like this
```js
pymChild.sendHeight();
```
## Social share parent page's URL
When a user clicks a share button from your blueprint, often you want to share the parent page's url. `sendMessage` function in Pym.js can be used to send the parent page's url to the blueprint.

Save the snippet below as `embed.txt.erb`
```html
<div data-analytics-class="embed" data-analytics-viewport="autotune" id="<%= slug %>__graphic"></div>
<%=javascript_include_tag('pym') %>
<script>
	var pymParent = new pym.Parent('<%= slug %>__graphic', '<%= absolute_page_url %>');
	pymParent.onMessage('childLoaded', function() {
		pymParent.sendMessage('setShareUrl', document.URL);
	});
</script>
```
The script above waits for the child page, i.e. the blueprint to send a childLoaded message before sending its URL to the child. For this in the blueprint's javascript add the following

1. Create a Pym Child and send `childLoaded` message
```js
var parentPageUrl = document.URL,
   pymChild = new pym.Child();
pymChild.sendMessage('childLoaded', 'ready');
```
> Don't forget to continue to call `sendHeight()` when content height changes

2. Add a listener for the `setShareUrl` message as follows
```js  
  pymChild.onMessage('setShareUrl', function(data) {
    data = JSON.parse(data)
    parentPageUrl = data.url;
```
