# HTML Foundation

## Introdcution

- HTMl (Hyper Text Markup Language)
- Defines the strucuture and content of the webpages.
- Used to create the all of the paragrapphs, headings, lists, images, links that makes up a typical webpage.

### Elements & Tags

- Almost all elements on an HTML page are just pieces of content wrapped in opening and closing HTML tags.
- HTML tags are essential building blocks that define the structure and content of a webpage.
- Opening tags tell the browser that this is the start of an HTML element. They are comprised of a keyword enclosed in angle brackets <>. For example, an opening paragraph tag looks like this: <p>.
- Closing tags tell the browser where an element ends. They are almost the same as opening tags; the only difference is that they have a forward slash before the keyword. For example, a closing paragraph tag looks like this: </p>.
- Using the correct elements for content is called semantic HTML.
- A full paragraph element looks like this:

```powershell<p>some text content</p>```

### Void Tags

- Some HTML elements do not have a closing tags and it's know as void elements. eg - <br/>, <img/>...etc
- Also know as self-closing tags.
- Browsers will be able to render them just fine, but the latest version of the HTML specification discourages their use and considers them invalid.

## HTML Boilerplate

- For creating the html file we need to create the file with the extension .html -- index.html
- It is worth noting that we named our HTML file index. We should always name the HTML file that will contain the homepage of our website index.html. This is because web servers will by default look for an index.html page when users land on our websites – and not having one will cause big problems.

### The Doctype

- Every HTML page starts with a doctype declaration. The doctype’s purpose is to tell the browser what version of HTML it should use to render the document. The latest version of HTML is HTML5, and the doctype for that version is <!DOCTYPE html>.

### HTML Element

- Root element of the file starts with the <html> after the doctype declaration.

### Atrributes

- Provides additional information about the HTML elements.
- lang = speifices the langauge of the text content in that element.

### HEAD Element

- <head> element where we put the meta-information about our wepages.
- <meta> element with the charset encoding of the webpage. <meta charset="UTF-8">
- Setting this up means that the webpage will display the special symobls and characters from different lanagues correclty in the browser.

### Title Element

- Gives the webpages a human readable title. which will be displayed in our webpage's browser tab.
- Default to it's file name if not given.

### Body Element

- <body></body> - All the content will be displayed to user will go - the text, images, links, and so on.


## Note : 

- You can press the ! direct into the vscode and it will auto generate the boilerplate.

