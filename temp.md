# Sample App
There is a sample android app available in the github repo that uses slate templates. Please refer to the sample for more detailed information.

# Setup
The setup for slate-templates involves 3 things:

### 1. Entries in styles.xml ( this will not be necessary in the next version )
Slate templates uses tags that are very similar to html. This includes headings, texts and images.

1. headings h1 to h6
2. text sizes text1 to text 6
3. image icon sizes small, mid, large, xlarge are supported

To automatically have text scaled to different resolutions, we have created default styles for h1-h6 and text1-text6 and for images. These need to be in your **styles.xml**. Here is the setup. You can also copy this from the sample app above. 

**Note:** This step will not be necessary in the next version of slate templates as it will done programmatically in slate code.


```xml
<!-- Refer to styles.xml in the sample app -->  
<!-- Base text styles -->    
       
    <!-- Headings and Text ( size 1 - 6 ) -->    
    <style name="H1" parent="AppTextHeadingBase">
        <item name="android:textSize">36sp</item>  
    </style>
    <style name="H2" parent="AppTextHeadingBase">
        <item name="android:textSize">32sp</item>
    </style>
    <!-- Normal text ( size 1 - 6 ) -->   
    <style name="Text1" parent="AppTextBase">
        <item name="android:textSize">34sp</item>
    </style>    
    <style name="Text2" parent="AppTextBase">
        <item name="android:textSize">30sp</item>
    </style>

    <!-- Image icon sizes ( small - xlarge ) -->   
    <style name="IconSmall" parent="AppTextBase">
        <item name="android:layout_width">24dp</item>
        <item name="android:layout_height">24dp</item>
    </style>
    <style name="IconMid" parent="AppTextBase">
        <item name="android:layout_width">36dp</item>
        <item name="android:layout_height">36dp</item>
    </style>
    <style name="IconLarge" parent="AppTextBase">
        <item name="android:layout_width">48dp</item>
        <item name="android:layout_height">48dp</item>
    </style>
    <style name="IconXLarge" parent="AppTextBase">
		<item name="android:layout_width">72dp</item>
        <item name="android:layout_height">72dp</item>
    </style>
```

### 2. A theme file in assets folder 
Slate uses a styles / theme file that closely mimics css and tools like sass/less to have support for variables. You can also use this file to setup custom styles for tags in your templates. Refer to the styles wiki page for more information. 

1. styles file must be located in the assets folder
2. there is a default styles file supplied called **slate_theme_default.txt**
3. you can configure slate template to use this default **slate_theme_default.txt**

**NOTE:** In the next version of slate templates, we will support a 'dp' suffix for font-sizes, which will make step 1 above unnecessary.

```css
// refer to slate_theme_default.txt in the sample app.
vars
{	
	...
	themeColor:	       @app.themeColor;
	baseTextColor:         @app.textColor;
	baseTextColorAccent:   @app.textColorAccent;
        ....
}

group:core
{
	h1 {  font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
	h2 {  font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
        ....

	text1 {  color: @baseTextColor;  }
	text2 {  color: @baseTextColor;  }
...
```

### 3. Java setup code
The java code below can be used to load a slate template and get the generated control.
You only need to initialize the code once

```java
TemplateService svc = new TemplateService();
if( !_isInitialized )
{
   // 1. give the templating the activity
   // This is the easiest way to setup the context,
   // resources, windows manager on the templating system.
   svc.initialize((Activity)this);

   // 2. Now set the resource strings / images
   svc.Context.ResourceStyles = R.style.class;
   svc.Context.ResourceStrings = R.string.class;
   svc.Context.ResourceImages = R.drawable.class;

   // 3. Load the theme file ( just like css )
   svc.registerDefaultStyles();
   svc.setThemeVariable("textColorAccent", "#2980B9", true);
   svc.loadThemeFile("slate_theme_default.txt");
}

// 4. Put some data into template
svc.setData("firstName", "john doe");       

// 4. Now execute template (must be located in assets folder )
TemplateView tview = svc.executeTemplateFile("slate_sample1.txt");
page.addView(R.id.pnlContainer, tview.RootView);
```