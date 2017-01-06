# TEMPLATES

## Table of Contents

* [Html](#html)
  * [Elements](#html-elements)
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v
* v


*
*
*
*

*
*
*
*

*
*
*
*

*
*
*
*

*
*
*
*

*
*
*
*


## 1 HTML

### 1.1 Elements
### 1.1 Elements
### 1.1 Elements
### 1.1 Elements

* Add closing tags to elements that aren't self-closing. [1]
* Don't add the forward slash for self-closing elements. [2]
* Avoid unnecessary markup, such as surrounding a block element in a <div>. [3]
* Use lowercase, not uppercase.

#### Code

```html
<!--Do this-->
<ul>
  <li>Item 1</li>
  <li>Item 2</li>
</ul>
<input type="text">

<!--Not this-->
<DIV>
  <UL>
    <LI>Item 1
    <LI>Item 2
  </UL>
</DIV>
<INPUT type="text" />
```

#### Reasoning

* There's less of a chance of error because of an unclosed tag. [1]
* The forward slash is no longer needed according to the spec. [2]
* Concise markup requires more thought and planning, but pays off in performance and maintainability. [3]

