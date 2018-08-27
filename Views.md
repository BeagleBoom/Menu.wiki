To show elements inside the UI, a View has to be created. A view consists of HTML and Javascript code, which runs in the Browser. Since Midori is used as the default Browser on BeagleBoom, the ECMA 6 standard is not fully supported.

# Files
To add a new view two files have to be added to the system. Assuming the views name is `test`:

<dl>
<dt>/static/controller/test.js</dt>
<dd>
The file has to contain a function which is called the same as the view name with a preceding "$" sign.
```js
function $view(){
//content
}
```
</dd>
<dt>/static/templates/view.html</dt>
<dd>The html and css for the view. Handlebars can be used for conditional rendering. The data provided in the `api.display` call can be accessed inside the template.</dd>
</dl>