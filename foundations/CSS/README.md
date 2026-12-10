# Introdcution to CSS

The CSS stands for Cascading Style Sheet. It' used to beautify with the HTML webpage strcutures.

There are three ways to add the CSS to HTML:

- External CSS
- Internal CSS
- Inline CSS

1. External CSS :

```powershell <head>
<link rel="stylesheet" href="styles.css>
</head>```

- Keeps the HTML and CSS files seperated.
- We need to only update the css in the once place. 

2. Internal CSS :

```powershell <style>
p {color: red}
</style>```

- you place the css in the <style> tag.
- the style tag will be place in the head tag. 

3. Inline CSS :

```powershell <body>
<div style=""color:red; background-color:black;>inline css </div>
</body>```

- this is will come in the html itself.
- increase the code length and makes it complex to understand.
- we use the style attribute in this. 

prefernces of the methods:  inline > internal > external 


### Basic Syntax of the CSS:
selector - div.bold-text {
properlty - font-weight : 400; - value
}

- Selector : Selectors refer to the HTML elements to which CSS rules apply
	1. Universal Selectors : The universal selector will select elements of every type (as in the whole document), hence the name “universal”, and the syntax for it is a simple asterisk. 
	2. Type Selectors : A type selector (or element selector) will select all elements of the given element type, and the syntax is just the name of the element:
	3. Class Selectors : Class selectors will select all elements with the given class, which is just an attribute you place on an HTML element. Note the syntax for class selectors: a period immediately followed by the case-sensitive value of the class attribute. 
	4. ID Selectors : ID selectors are similar to class selectors. They select an element with the given ID, which is another attribute you place on an HTML element. The major difference between classes and IDs is that an element can only have one ID. It cannot be repeated on a single page and should not contain any whitespace. It can be used with the # at start in the css file.

- In the Class and ID selector the name can't start with the number.

	5. The Grouping Selectors : This is useful when the 2 groups of elements that share the some of their style declaration.

	6. Chaining Selector : Chainging styles together to display uniquncess into html tag. except for chainging more than one type selector.
	In general, you can’t chain more than one type selector since an element can’t be two different types at once. For example, chaining two type selectors like div and p would give us the selector divp, which wouldn’t work since the selector would try to find a literal <divp> element, which doesn’t exist.

	7. Descendant Combinator : Written as single space between selectors.
	A descendant combinator will only cause elements that match the last selector to be selected if they also have an ancestor (parent, grandparent, etc.) that matches the previous selector.
	So something like .ancestor .child would select an element with the class child if it has an ancestor with the class ancestor. 

### Properties to get started with

- color, background-color,
- For the actual value we use the keyword like : color: red.
- They also accepts the HEX, RGB, HSL value.


### Typography basics and text-align

- font-family : can come as single or comma seperated value.
- we use the double quotes for the family name"".
- in generic name we dont need to use the double quote.

- font-size : sets the size of the font.
- font-size :22px

- font-weight: affects the boldness of text.
- font-weight : 500
- supports a number between 1 to 1000
- also support the word "bold".

- text-align : will align text horizontally within in an element.
- common keyword : text-align: center

- width and height : sets the respective width and height.
- used specific for the img element.
- default are the actual size of the image.


## The Cascade

The cascade is what determines which rules actually get applied to our HTML. There are different factors that the cascade uses to determine this.
- your CSS will always override what the browser set by default.

Prefernces for the selectors : 
ID > Class > Type selectors


## Box Model in CSS

Every single thing on a webpage is a rectangular box. These boxes can have other boxes in them and can sit alongside one another.

- padding: increases the space between the border of a box and the content of the box.
- border : adds space between the margin and padding. (even if it's only a pixel or two).
- margin : increase the space between the border of a box and the border of adjacnet boxes.

- hierarchy : content -> padding -> border -> margin.

## Block Line and Inline

- We can modify the box models using the box-sizing property. 
- CSS has 2 box types block and inline. it determine the element behaviour and interactions. the display property contrls how HTML elements appear on the web page. 

- block :  stacked atop each other. each element starting on new line. 
- inline : they appear in line with whatever elements they are placed beside. eg - <a> tag
- inline-block : this behave like inline elements but with block style padding and margin. display-inline-block

### Divs and Span :
- div : a generic block level container. behave like a rectangular section with full width of parent and start on new line. used for group related elements.
- components such as - cards, sections, sidebar, navigations

- span : a generic inline level container. sits inside a line of text and only takes up as much as space as its content. 
- used for the styling or scripting small pieces inside a line.


### Introduction to Flexbox

- Used for positioning elements.
- Flexbox is way to arrange items into rows and columns. these items will flex (grow and shrink) based on the rules.
- A flex container is any element that has display: flex on it. A flex item is any element that lives directly inside of a flex container.

### Growing and Shriking 

- The flex shorthand
- flex can be set on the flex item. 
- Shorthand properties are CSS properties that let you set the values of multiple other CSS properties simultaneously. Using a shorthand property, you can write more concise (and often more readable) stylesheets, saving time and energy.

- flex is actually shorthand for the flex-grow, flex-shrink, flex-basis.
- flex-grow: 1, flex-shrink: 1, flex-basis : 0.
- flex-grow : expects a single number as its value and that number is used as the flex item's growth factor.

-flex-shrink : similar to flex-grow but sets the shrink factor of a flex items.
- flex-shrink only ends up being applied if the size of all flex items is larger than their parent container. 
- flex-shrink : 1 will shrink evenly for all the items. if you don't want you can specify as flex-shrink :0.


- flex-basis : sets the initial size of a flex item.
- deafult value is 0%.
- There is a difference between the default value of flex-basis and the way the flex shorthand defines it if no flex-basis is given. The actual default value for flex-basis is auto, but when you specify flex: 1 on an element, it interprets that as flex: 1 1 0. If you want to only adjust an item’s flex-grow you can do so directly, without the shorthand. Or you can be more verbose and use the full 3 value shorthand flex: 1 1 auto, which is also equivalent to using flex: auto.

- flex-auto :
- flex-auto : it default to flex-grow: 1, flex-shrink-1, flex-basis: auto.


### Axes :
- use of the flex direction proplerty.
- default direction of the flexbox is horizintally or row.
- can be changed to vertical or column.
- flex-direction : column;

- there are 2 axes : 1. main and 2. cross axis
- when we change the flex-direction the above axis directions are getting changed.
- flex-direction: row - puts the main axis to horizintal (left-to-right).
- flex-direction : column - puts the main axeis vertical (top-to-bottom).
- default one is flex-direction:row 

- flexbox has used the rule flex: 1 on all flex items, which makes the items grow or shrink equally to fill all of the available space.

### Alignment :

- alignment items in the flex container bith vertically and horizontally.
- display: flex; -- align items evently in all avialable space.
- justify-content: center; -- aligns items horizontally 
- aligne-items: center;  -- aligns items to vertically.
- gap : 8px;  -- adds specified space between flex items.

