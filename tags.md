# Supported tags
slate templates supports most of the tags representing controls in android / windows.


## supported tags
there are only a few tags needed to support most major structures for content.

| tag | purpose  | default attribute | example |
| :------------ | :------------ | :------------ | :------------ |
| h1 - h6 | heading text | text | h1 'heading 1' |
| text1 - text6 | normal text | text | text5 'this is text 6' |
| p | paragraph text ( text6 with margins ) | text | p 'this is paragraph' |
| list | container | mode=( across, down ) | list across { ... } |
| img  | image | src | img 'weather_sunny.png' |
| circle | cirlce shape | width | circle 30 |
| box| box to hold only 1 element | width |  |


## common attributes

1. each tag can have a collection of attributes in the form of key=value pairs ( like html ).
2. each attribute value does NOT need to be enclosed in quotes "" such as for numbers and predefined values such as left, center, right. "list mode=across width=200 { .. }"
3. each tag has a default attribute so you can omit this name and just provide the value right after the style e.g. h3.accent 'this is heading 3'

below are the most common attributes supported ( which are the same as most android/windows phone attributes )

| name | type | used for | default value | examples |
| :------------ | :------------ | :------------ | :------------ |:------------ |
| text| string | **h1** to **h6** **p** **text1** to **text6** | '' | text='text goes here' NOTE: text is the default attribute, so the word text= can be omitted completely and written as h2 'heading 2' refer to default attributes for more info |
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