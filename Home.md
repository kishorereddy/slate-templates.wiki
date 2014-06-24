Like most templating engines, Slate templates consists of 3-4 major components/phases. these include the templates themselves and the features supported. The syntax for the tags, and how to supply data to the template.

1. [basics](https://github.com/kishorereddy/slate-templates/wiki/basics)
2. [tags](https://github.com/kishorereddy/slate-templates/wiki/tags)
3. [templates](https://github.com/kishorereddy/slate-templates/wiki/templates)
4. [styles](https://github.com/kishorereddy/slate-templates/wiki/styles)
5. [data](https://github.com/kishorereddy/slate-templates/wiki/data)

## Use cases
Listed below are some of the most common use cases for templates and how to execute them for android in java.

### Setup
```Java

TemplateService svc = new TemplateService();
TemplateView tview = svc.executeTemplate(" text5.accent.strong 'hello world!' ");

page.addView(R.id.pnlContainer, tview.RootView);
```


### 1: Load data
```Java
TemplateService svc = new TemplateService();

// You can programmatically supply the data to the template.
// 1. Put in simple data values.
svc.getData().putData("name", "slate");
svc.getData().putData("isActive", false);
svc.getData().putData("total", 304);
svc.getData().putData("activeDate", new Date(2014,4,2));

// 2. Put in a hashmap data value named "weather"
HashMap<String, Object> weatherData = new HashMap<String, Object>();
weatherData.put("todayHigh", 60);
weatherData.put("todayLow", 40);
weatherData.put("todayConditions", "Sunny");
svc.getData().putData("weather", weatherdata);

// 3. In the template you can then refer to the data 
// text6 @weather.todayHigh
// text6 @weather.todayLow
// text6 @weather.todayConditions

// 4. You can also put a custom object
// NOTE: The class must implement IValueStore ( refer to examples )
// This is allow retrieval of either Fields and/or properties.
// This allows you to also control the naming convention e.g. camel case.
User user = new User("john", "doe", 30);
svc.getData().putData("user", user);

// Now you can get the custom objects properties or fields.
// text6 @user.firstName
// text6 @user.age

// 5. You can also put in lists of data
List<User> users = new ArrayList<User>();
users.add(new User("john", "doe", 30));
users.add(new User("john", "doe", 30));
svc.getData().putData("user", user);
```


### 2: Load theme
```Java

String themeContent = "";

TemplateService svc = new TemplateService();
Theme theme = svc.loadTheme(themeContent);

```


### 3: Load template
```Java

TemplateService svc = new TemplateService();
TemplateView tview = svc.executeTemplate(templateContent);
```


### 4: Load template and get the generated control
```Java

TemplateService svc = new TemplateService();
TemplateView tView = svc.executeTemplate(templateContent);
View view = tview.View;

// Now you can add the generated view to your UI.
((ViewGroup)findViewById(R.id.panel1)).addView(view);
```


### 5: Load template and get the generated control
```Java

TemplateService svc = new TemplateService();
TemplateView tView = svc.executeTemplate(templateContent);

// 1. Get control by name ( if name was setup in template )
View view = tview.getViewByName("firstName");

// 2. Controls get ids ( incrementing integers ), get id of view
int id = tview.getViewId("firstName");

// 3. With the id, you can also retrieve the view by id
View view = tview.getViewById(id);
```


### 6: Register click handler
```Java
TemplateView tView = svc.executeTemplate(templateContent);
tview.registerClickHandler("firstName", this);
tview.registerClickHandler(tview.getViewIdByName(, this);
```