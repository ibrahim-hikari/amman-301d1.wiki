# Handlebars
- **Handlebars:** is a powerful engine that provides a separation of the generation of HTML from the rest of your JS and write cleaner code.

### Adding Handlebars to your code:
1. Go to [handlebarsjs](http://handlebarsjs.com/).
1. Download the latest version.
1. Include the library in your HTML using `<script>` tag
- you can also use a CDN-hosed version.

### Templates:
- Include your template in a `<script>` tags with a special type attribute `type="text/x-handlebars-template"` 
- The templates can contain HTML & text using `{{}}` **OR** `{{{}}}`, this symbol called handlebar expression.
- See the example below: 
``` 
<script id="horns-template" type="text/x-handlebars-template">
    <div id="{{keyword}}">
        <h2>{{title}}</h2>
        <img src="{{image_url}}" alt="">
        <p>{{description}}</p>
    </div>
</script>
``` 
```
<!-- Here where the content will display -->
<section id="photo-template">
</section>
```

### Expressions:
- `{{}}`: put here any data you want.
- `{{{}}}`: this expression used if you want to print raw HTML.

### Context:
- Anything lies in the curly braces.

### Helpers:
- These are functions included in the templates that you can call, and to do that just use it as expression, also it helps you reuse code and create complex templates.

### Block helpers:
- Similar to the regular helpers but with opening and closing tag.
- Complicated to create, but very powerful.
- You have the ability to use them to create in reusable way a large blocks of HTML.


# FlexBox:
- **The FlexBox Layout Module** helps to design a structure that has flexible responsive layout without using float or positioning.

- To get able to use flexbox, first you need to define a flex container using  `display: flex` this property goes to the container that you need to use the flexbox layout to its content.

- List of some flexBox properties and their values:
```
flex-direction: column;
              : column-reverse;
              : row;
              : row-reverse;

flex-wrap: wrap;
         : nowrap;
         : wrap-reverse;

flex-flow: row wrap;
         : column nowrap;

/* flex-flow is a combination of flex-direction and flex-wrap */

justify-content: center;
               : flex-start;
               : flex-end;
               : space-around;
               : space-between;

align-items: center;
           : flex-start;
           : flex-end;
           : stretch;
           : baseline;
         
align-content: center;
             : flex-start;
             : flex-end;
             : stretch;
             : baseline;
```
## This game will help you understand FlexBox better [FLEXBOX FROGGY](https://flexboxfroggy.com/)
# [See Read03 on wiki](https://github.com/ibrahim-hikari/amman-301d1/wiki/Read03)