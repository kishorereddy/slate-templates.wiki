templates are defined in a normal text file.
there are few key features that templates support

## 1. associate template to style group
In the example below the .core links the template to the css style group called "core" in your style file.

```javascript
template.core
{
   list down
   {
       text6 'this is text1'
       text6 'this is text2'
   }
}
```

## 2. using comments
1. Comments are in the form of // just like in java. 
2. Multi-line comments /* */ are NOT supported.

```javascript
template.core
{
   list down
   {
       // this is comment 1
       text6 'this is text1'

       // this is comment 2
       text6 'this is text2'
   }
}
```

## 3. pre-processor directive
You can use pre-processor directives ( like #define in c# or c++ )
This comes in handy in the example below which defines test-data and checks for this to load some sample data for the template
```javascript
define test-data
setup 
{	
	ifdef test-data	
		set events = [		
			{ DayName : 'MON', Title: 'Event 1', Location: 'Conference room a', StartTime: '1:30 pm' },
			{ DayName : 'TUE', Title: 'Event 2', Location: 'Conference room b', StartTime: '2:30 pm' },
			{ DayName : 'WED', Title: 'Event 3', Location: 'Conference room c', StartTime: '3:30 pm' },
			{ DayName : 'THU', Title: 'Event 4', Location: 'Conference room d', StartTime: '4:30 pm' },
			{ DayName : 'FRI', Title: 'Event 5', Location: 'Conference room e', StartTime: '5:30 pm' },
		]
	endif
}
```

## 4. setup section for data ( optional )
A nice feature of the template is to provide a "setup" section which allows you to define variables such as arrays and dictionaries for the purpose of loading up some sample data for the template.
```java
define test-data
setup 
{
	# 2. configures the data during design mode
	ifdef test-data	
		set days = [
			{
				DayName : 'MON', DayDate: 20, 
				TempHigh: 40, TempLow: 25, AlarmTime: '9 am', 
				FirsteventTime: '10:00 am', TotalEvents: 2, TotalBdays: 3
			},
			{
				DayName : 'TUE', DayDate: 21, WeatherImage: 'weather.sun.medium.png', 
				TempHigh: 40, TempLow: 25, AlarmTime: '9 am', 
				FirsteventTime: '10:00 am', TotalEvents: 2, TotalBdays: 3
			},
			{
				DayName : 'WED', DayDate: 22, WeatherImage: 'weather.sun.medium.png', 
				TempHigh: 40, TempLow: 25, AlarmTime: '9 am', 
				FirsteventTime: '10:00 am', TotalEvents: 2, TotalBdays: 3
			},
			{
				DayName : 'THU', DayDate: 23, WeatherImage: 'weather.sun.medium.png', 
				TempHigh: 40, TempLow: 25, AlarmTime: '9 am', 
				FirsteventTime: '10:00 am', TotalEvents: 2, TotalBdays: 3
			},
			{
				DayName : 'FRI', DayDate: 24, WeatherImage: 'weather.sun.medium.png', 
				TempHigh: 40, TempLow: 25, AlarmTime: '9 am', 
				FirsteventTime: '10:00 am', TotalEvents: 2, TotalBdays: 3
			}
		]
	endif
}
template.core
{
	list across
	{			
		@each( day in days )
		{
			list.col2 down
			{
				text6.accent  @day.DayName	 alignh='center'		
				text6.strong  @day.DayDate	 alignh='center'		
				img @day.WeatherImage alignh='right'  	
				text6.accent   @day.TempHigh	 alignh='center'		
				text6   @day.TempLow	 alignh='center'		
				text6   @day.AlarmTime		 alignh='center'	
				text6   @day.FirsteventTime	 alignh='center'
				text6  @day.TotalEvents	alignh='center'
				text6  @day.TotalBdays	alignh='center'	
			}
		}
	}
}
```




