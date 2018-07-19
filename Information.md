# Wiki tips and tricks
## Links in wiki to other page
* Links to other pages in the wiki can be specified as relative or absolute
eg https://github.com/oliverhayden/hello-world/wiki/Information or Information 

* Renaming pages does not update links in other pages

# GitHub Pages project page
https://oliverhayden.github.io/hello-world/
You can include resources with syntax like this
<script src="https://cdn.rawgit.com/oliverhayden/hello-world/<commitnum>/subscript.js" type="text/javascript"></script>
but mime-types have to match which stops inclusion of code for ruby.rb. The directive is sent by the github server and obeyed by the browser itself.
An example of an error message that would be received is <pre> SEC7112: Script from https://cdn.rawgit.com/oliverhayden/hello-world/310cb8b/runme.rb was blocked due to mime type mismatch <pre>