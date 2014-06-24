# Supported tags
slate templates supports most of the basic tags representing controls in android / windows.
Other tags are coming up in the next version. check the main page for upcoming releases.

**most values for attributes can be supplied as variable references** 

example:
```javascript
// 1. omitting default attribute name 
// and referencing variable name passed into template
text6 @fullName

// 2. reference variable passed into template
text6 @fullName

// 3. reference to android strings resources
text6 @r.strings.samplename

// 4. use static text
text6 'john doe'

// 5. explicitly specifying the text=
text6 text=@fullName

```

## summary
the following tags are currently supported in slate. more tags / controls will be supported soon in the next release, including scrollview, button, check and more.


| tag | purpose  | default attribute | example |
| :------------ | :------------ | :------------ | :------------ |
| h1 - h6 | heading text | text | h1 'heading 1' |
| text1 - text6 | normal text | text | text5 'this is text 6' |
| p | paragraph text ( text6 with margins ) | text | p 'this is paragraph' |
| list | container | mode=( across, down ) | list across { ... } |
| img  | image | src | img @ic_weather_sunny |
| circle | cirlce shape | width | circle 30 |
| box| box to hold only 1 element | width |  |


# Text
text tags are the most common and closely match html tags

**default attribute** text

| type | tag names | examples |
| :------------ | :------------ |:------------ |
| headings | h1 - h6 | h1 'heading 1' |
| normal text| text1 - text6 | text6 'this is small text' |
| paragraph | p | p 'this is paragraph text' |

### supported attributes
| attribute name| allowed value | description | examples |
| :------------ | :------------ |:------------ |
| text| string | testing | text='some text here'  |
| color | string | testing |color='some text here'  |
| emptyvalue | string | testing | text='some text here'  |
| suffix | string | testing | text='some text here'  |

**examples**

```javascript
// The different heading sizes 1-6.
h1 text='heading 1 ( biggest )'
h2 text='heading 2'

// Omitting default attribute text=
h6 'heading 6 ( smallest )'

// Normal text sizes 1 - 6
text1 text='this is normal text in size 1 ( biggest )'
text2 text='this is normal text in size 2'

// Omitting default attribute text=
text6 'this is normal text in size 6 ( smallest )'
p     'paragraph text'

```


# Images

**default attribute** src

### supported attributes
| attribute name| allowed value | examples |
| :------------ | :------------ |:------------ |
| src | @ic_icon or @variableName | img @ic_alarm  |
| width | number | img width=100 |
| height | number | img width=100 height=120 |

**NOTE**: 

1. Using pixels for width / height is not recommended to enable UI elements to scale to different device resolutions
2. Instead, you can link styles to images. 
3. Soon, slate will support specifying dp for width/height. such as width=100dp


**examples**

```javascript
// 1. set the image to the alarm icon ( in android drawable folder )
img src=@ic_alarm width=100 height=100

// 2. avoid using pixels... instead use styles and default attribute 
img.iconSmall @ic_alarm

// 3. you can also set the image source dynamically by referencing a variable.
img.iconMid @weather.currentImage

```


# Lists

**default attribute** mode

### supported attributes
| attribute name| allowed value | examples |
| :------------ | :------------ |:------------ |
| mode| across or down | list across { ... } |
| background-color| string color or hex value | list down background-color='Red' { ... } |
| common attributes |  | refer to section below |


**examples**

```javascript
// 1. list across
list mode=across { }

// 2. list down omitting default attribute name
list down { }

// 3. specify background color
list down background-color='Red' { }

// 4. specify background color hex
list down background-color='#cccccc' { }

// 5. with children
list down
{
   p 'paragraph text 1'
   p 'paragraph text 2'
}

// 6. Now list children with variable widths based on the parent
list across
{
    p 'paragraph text 1' width='40%'
    p 'paragraph text 2' width='60%'
}

```


## common attributes

1. each tag can have a collection of attributes in the form of key=value pairs ( like html ).
2. each attribute value does NOT need to be enclosed in quotes "" such as for numbers and predefined values such as left, center, right. "list mode=across width=200 { .. }"
3. each tag has a default attribute so you can omit this name and just provide the value right after the style e.g. h3.accent 'this is heading 3'

below are the most common attributes supported ( which are the same as most android/windows phone attributes )

| name | type | used for | default value | examples |
| :------------ | :------------ | :------------ | :------------ |:------------ |
| text| string | **h1** to **h6** **p** **text1** to **text6** | '' | text='text goes here'  |
| color| string | **h1** to **h6** **p** **text1** to **text6** | default text color | color='Red' or color='#242424' |
| background-color | string | **list**, **box** |  default background color | color='Red' or color='#242424' |
| mode | across or down | **list** | down | list mode=across or list across |
| width | number | all | match_parent | width=200 |
| height| number | all | wrap_content | height=200 | 
| margin | string | all | 0| margin='10,0,10,5' | 
| margin-left | number | all | 0 | margin-left=200 |
| margin-top | number | all | 0 |  margin-top=200 |
| margin-left | number | all | 0 | margin-left=200 |
| margin-bottom | number | all | 0 |  margin-bottom=200 |
| alignh | left or center or right  |  all | left | alignh=center |
| alignv | top or center or bottom|  all | center | alignv=center |


