# basics
listed on this page are all basic syntax, supported tags, default attributes and other information needed to get you started with slate template tags.

## 1. syntax
the fundamental structure of the tag form is :

```javascript

tag:{name}.{style1}.{style2} ( {attribute}* ) { {body} }

```

## 2. ids
you can create ids / names for a tag by suffixing the tag with :{name}

**optional**

example:
```javascript
text6:firstName 'john'
text6:lastName  'doe'
```


## 3. styles
you can link 1 to maximum 5 styles to a tag by suffixing the tag with .{stylename}.

**optional**

example:
```javascript
text6.accent        'this is accented'
text6.accent.strong 'this is accented and bolded'
```

## 4. attributes
just like xml tags can have attributes ( key=value pairs ). some differences are

**optional**

```javascript
// In this example mode=down can be written as just down
// refer to default attributes below:

// 1. Explicitly defined attributes
list ( mode=down background-color='Red' )
{
}

// 2. Without parenthesis ( ), a newline is assumed to end the tags attributes
list mode=down background-color='Red'
{
}

// 3. Each tag has a default attribute, so the default attribute name can be removed.
list down background-color='Red'
{
}

// 4. Its bad practice to hard code colors so use styles instead.
list.accent down
{
}

```



## 5. default attributes
to provide a very concise syntax, most tags have what are called default attributes. the name of the default attribute for a tag can be omitted and the value can simply be supplied.
 
**the value for the default attribute must come after the tag and its optional id, style(s).**

example: text tags ( h1 to h6, p and text1 to text6 ) have the default attribute text=value
```javascript
// 1. explicitly specify the text for a text tag
text6  text='john'
text6  text='doe'

// 2. use default attribute
text6 'john'
text6 'doe'

// 3. combining ids, styles and default attributes
text6:firstname       'john'
text6:lastname.strong 'doe'

// 4. list with explicit default attributes
list mode=down
{
}

// 5. list using def
list down
{
}

```


## 6. child elements
nested tags are supported in slate. some tags such as a list can have child tags and those child tags can have child tags. currently, only the **list** can have child tags.

example:
```javascript
list down
{
   h1 'heading 1'
   
   // Child list goes across and has 3 text fields
   // NOTE: .col4 is a reference to a style that takes up
   // 33% of it parent containers width.
   list across
   {
       text6.col4 'col 1 of 3'
       text6.col4 'col 2 of 3'
       text6.col4 'col 3 of 3'
   }
}
```

## 7. more examples
```javascript
list down height=200
{   
   img 'icon_event' width=30
   text5:title.accent 'Dinner in the city'
   text5.time      '7 pm'
   text6.location  'City winery'
}

```


## examples
| tag part | example | desc
| :------------ | :------------ | :------------ |
| name | h1:title | heading text with name='title' | 
| style | h1.accent | heading with css style='accent' | 
| name + style | h1:title.accent | heading with name and style set | 
| name + multiple styles | h1:title.accent.strong | set multiple styles  | 
| default attribute value | h1:title.accent 'heading 1' | text='heading 1' first attribute key optional | 
| explicit attribute | h1:title.accent text='heading 1' | heading with text='heading 1'  | 
| explicit attributes | h1:title.accent text='heading 1' alignh='center' | multiple attributes  | 
| attribute enclosure | list( width=100 height=200 ) { } | multiple atts enclosed by ( ) - optional  |
| children | list across { text1 'test1' } | use braces { } to designate block/children.    | 

 