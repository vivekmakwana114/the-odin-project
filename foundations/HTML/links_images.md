# Links & Images

## Introduciton

- Links are used to link one HTML page to another HTML Page.
- That's why it's called the web.

### Anchore Elements

- To create a link in the HTML, we use the anchor element.
- An anchore element is defined by wrapping the text or another HTML element we want to be a link with an <a> tag.
- With the html attribute href we can make the <a> tag work to link to another page.
- Attributes is of 2 parts - name and value. all attirbute not require values.
- we use the href (hypertext refernce) to link the anchore tag to other page. 
- you can link any assets like - videos, pdf files, images and so on.
- default the linked page open in the same webpage.
- we need the target attribute so we can open the page in the new tab. 
- While href specifies the destination link, target specifies where the linked resource will be opened.
- By default it will take the _self. which open the page in the current tab.
- There are several options you can use -- _blank(new tab), _self(current tab),  _parent, _top.
- the rel attributes is used to describe the relation between the current page and the linked document. 
- ex :
<a href="https://www.theodinproject.com/about" target="_blank" rel="noreferrer">About The Odin Project</a>
- rel types: noopener : prevents the new tab from accessing the original page.
- noreferrer : same as the noopener but also prevent certain deatils about the orginal apge from being passed to the new page. 


### Absolute and Relative Links:

- Absoulte Links : Links to pages on other websites on the internet are called absolute links.

- Relative Links : Links to other pages within our own websites are called relative links.
- This links do not inclue the domain name, since it is another apge on the same site.

- the link will be made up of following parts:
scheme://domain/path

-In the relative links there are no domain as it will assume that the link will be from the same domain name.

- ./ - at the start of the link means current directory.

## Images 

- To display an image in HTML. We use the <img> element. Unlike the other elements we have encountered, the <img> element as void. means that it doesn;t required the closing tag.
- It uses the src attribute which tell the browser where the images file is located.
- ./ (current directory), and ../(parent directory).
- The alt is used to describe an image. This will be helpful when the image is not being loaded.
- The height and width attributes in the image tag is used to helps browser layout the page without causing the page to jump and flash. 