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