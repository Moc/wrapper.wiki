A new Wrapper can easily be added through the admin area. This is also the place where you can see a list of the already existing wrappers, with options to edit them.

## Functionalities ##
**Title** *(optional)*
If you enter a title, this is the page title that will be used for your wrapper.

**URL** *(required)*
This is the link (URL) to the website you want to display within the Wrapper.

**Height** *(optional)*
This is the height of the iframe window (in pixels). You can also set this to 0 or leave this blank. The wrapper will then display on maximum format while still looking good within your layout.
*default value: 800 px*

**Width** *(optional)*
This is the width of the iframe window (in pixels). You can also set this to 0 or leave this blank. The wrapper will then display on maximum format while still looking good within your layout.
*default value: 100%*

**Scrollbars** *(optional)*
If enabled, the Wrapper frame will have scrollbars if this is neccesary to display the full website. If disabled, all scrollbars are hidden.
*default value: disabled*

**Userclass** *optional*
Here you can define which userlass is able to access this Wrapper.
*default value: Everyone (public)*

## Passing data through the Wrapper ##
Say you want to pass data through your iframe. This is possible by using the so-called "wrap_pass".
Wrap will attach the string contained in wrap_pass (key1=value1&key2=value2) and add it to the src tag of the iframe.

This may sound rather vague, so let's illustrate this by means of an example:

* Your wrapper URL is: "http://www.google.com/search",
* The ID of this wrapper is: 9,

You could make a search on google for "dogs" by using this link:
http://www.yourwebsite.com/e107_plugins/wrapper/wrapper.php?9&wrap_pass=q=dogs

This should wrap the first page google would produce for dogs.
Thus, the actual url that would be used in the iframe would be this:
http://www.google.com/search?q=dogs
