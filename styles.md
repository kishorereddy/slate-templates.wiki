styles in slates are defined in a separate text file.
there is a lot of similarity to css and slate styles also include some extra functionality that is similar to sass/less to reduce style duplication.


# 1. setup variables in file
```css
vars
{		
    baseFontSize:          50;
    baseTextHeaderWeight:  'bold';
    baseTextColor:         'Gray';
    baseTextColorAccent:   'Red';	
}
```

# 2. basic calculations
basic math calculations are available which include +, -, *, /

the example below creates h1 to h6 heading styles with decreasing font-sizes by a value of 4.

```css
vars
{		
    baseFontSize:          50;
    baseTextHeaderWeight:  'bold';
    baseTextColor:         'Gray';
    baseTextColorAccent:   'Red';	
}
group:core
{ 
    h1 { font-size:  @baseTopFontSize      ; font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
    h2 { font-size: (@baseTopFontSize -  4); font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
    h3 { font-size: (@baseTopFontSize -  8); font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
    h4 { font-size: (@baseTopFontSize - 12); font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
    h5 { font-size: (@baseTopFontSize - 16); font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
    h6 { font-size: (@baseTopFontSize - 20); font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
    h7 { font-size: (@baseTopFontSize - 24); font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
    h8 { font-size: (@baseTopFontSize - 28); font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
}
```

# 3. style group name 
you must provide a name for a style group. this allows you to link that group to a template
```css
vars
{		
    baseFontSize:          50;
    baseTextHeaderWeight:  'bold';
    baseTextColor:         'Gray';
    baseTextColorAccent:   'Red';		
}
group:core
{ 
    h1 { font-size:  @baseTopFontSize      ; font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
}
```

# 4. multiple style groups
you can have multiple style groups in a file.
each style group can be  linked to a different template.
```css
vars
{		
    baseFontSize:          50;
    baseTextHeaderWeight:  'bold';
    baseTextColor:         'Gray';
    baseTextColorAccent:   'Red';		
}
group:core
{ 
    h1 { font-size:  @baseTopFontSize      ; font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
}
```

# 5. style group inheritance
style groups can inherit from another style group.
this allows a level of reuse and extension on existing groups
```css
vars
{		
    baseFontSize:          50;
    baseTextHeaderWeight:  'bold';
    baseTextColor:         'Gray';
    baseTextColorAccent:   'Red';		
}
group:core
{ 
    h1 { font-size:  @baseTopFontSize      ; font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
}
group:eventlist inherits=core
{
    
}
```

# 6. loading themes in code
to load a theme in code you would do the following:
```java
import com.slate.templates.templating.*;

// 1. Get instance of template service
TemplateService svc = new TemplateService();

// 2. Add theme variables.
svc.loadThemeVariable("iconWtSmall", "80", true);
svc.loadThemeVariable("iconWtLarge", "300", true);

// 3. Get the theme file from your data source ( assets or elsewhere )
String themeContent = getAssetContent("default_theme.txt");

// 4. Now load the theme.
svc.loadTheme(_themeContent);

```



# 7. default style file provided
```css
vars
{	
	screenWidth:		   @app.screenWidth;
	themeColor:	   	       @app.themeColor;
	baseTopFontSize:       @app.textFontSizeMax;
	baseTextColor:         @app.textColor;
	baseTextColorAccent:   @app.textAccentColor;
	baseTextColorLight:    @app.textColorLight;
	baseTextColorContrast: @app.themeColorContrast;
	baseTextHeaderWeight:  bold;
}

group:core
{
	h1 { font-size:  @baseTopFontSize      ; font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
	h2 { font-size: (@baseTopFontSize -  4); font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
	h3 { font-size: (@baseTopFontSize -  8); font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
	h4 { font-size: (@baseTopFontSize - 12); font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
	h5 { font-size: (@baseTopFontSize - 16); font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
	h6 { font-size: (@baseTopFontSize - 20); font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
	h7 { font-size: (@baseTopFontSize - 24); font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
	h8 { font-size: (@baseTopFontSize - 28); font-weight: @baseTextHeaderWeight; color: @baseTextColor; }
	
	text1 { font-size:  @baseTopFontSize      ; color: @baseTextColor;  }
	text2 { font-size: (@baseTopFontSize -  4); color: @baseTextColor;  }
	text3 { font-size: (@baseTopFontSize -  8); color: @baseTextColor;  }
	text4 { font-size: (@baseTopFontSize - 12); color: @baseTextColor;  }
	text5 { font-size: (@baseTopFontSize - 16); color: @baseTextColor;  }
	text6 { font-size: (@baseTopFontSize - 20); color: @baseTextColor;  }
	text7 { font-size: (@baseTopFontSize - 24); color: @baseTextColor;  }
	text8 { font-size: (@baseTopFontSize - 28); color: @baseTextColor;  }
	
	.light        { margin:'0,0,0,0';  color: @baseTextColorLight;    }
	.strong       { margin:'0,0,0,0';  font-weight:bold; }
	.accentlight  { margin:'0,0,0,0';  color: @baseTextColorAccent; }
	.accent       { margin:'0,0,0,0';  color: @baseTextColorAccent; }
	.accentdark   { margin:'0,0,0,0';  color: @baseTextColorAccent; }
	.label        { margin:'0,0,0,0';  color: Gray; }
	.contrast     { margin:'0,0,0,0';  color: @baseTextColorContrast; }
	
	.left { alignh:'left'; }
	.center { alignh:'center'; }
	.right { alignh:'right'; }
	
	.col1  { margin:'10,0,0,10';  width: ( @screenWidth * .08 ); }	
	.col1b { margin:'10,0,0,10';  width: ( @screenWidth * .12 ); }	
	.col2  { margin:'10,0,0,10';  width: ( @screenWidth * .16 ); }
	.col2b { margin:'10,0,0,10';  width: ( @screenWidth * .20 ); }
	.col3  { margin:'10,0,0,10';  width: ( @screenWidth * .25 ); }
	.col4  { margin:'10,0,0,10';  width: ( @screenWidth * .33 ); }
	.col4b { margin:'10,0,0,10';  width: ( @screenWidth * .38 ); }
	.col5  { margin:'10,0,0,10';  width: ( @screenWidth * .42 ); }
	.col6  { margin:'10,0,0,10';  width: ( @screenWidth * .50 ); }
	.col7  { margin:'10,0,0,10';  width: ( @screenWidth * .58 ); }
	.col8  { margin:'10,0,0,10';  width: ( @screenWidth * .66 ); }
	.col9  { margin:'10,0,0,10';  width: ( @screenWidth * .75 ); }	
	.col10 { margin:'10,0,0,10';  width: ( @screenWidth * .83 ); }
	.col11 { margin:'10,0,0,10';  width: ( @screenWidth * .91 ); }
	.col12 { margin:'10,0,0,10';  width: @screenWidth      ; }
		
	.iconSmall  { width: @app.iconWtSmall; }
	.iconMedium { width: @app.iconWtMedium; }
	.iconLarge  { width: @app.iconWtLarge; }
	
	.marginl1   { margin-left: ( @screenWidth * .01 ); }
	.marginl2   { margin-left: ( @screenWidth * .02 ); }
	.marginl3   { margin-left: ( @screenWidth * .03 ); }
	.marginl4   { margin-left: ( @screenWidth * .04 ); }	
	.marginl5   { margin-left: ( @screenWidth * .05 ); }	
	.marginl6   { margin-left: ( @screenWidth * .06 ); }	
	.marginl7   { margin-left: ( @screenWidth * .07 ); }	
	.marginl8   { margin-left: ( @screenWidth * .08 ); }		
	.margint1   { margin-top: ( @screenWidth * .01 ); }
	.margint2   { margin-top: ( @screenWidth * .02 ); }
	.margint3   { margin-top: ( @screenWidth * .03 ); }
	.margint4   { margin-top: ( @screenWidth * .04 ); }	
	.margint5   { margin-top: ( @screenWidth * .05 ); }	
	.margint6   { margin-top: ( @screenWidth * .06 ); }	
	.margint7   { margin-top: ( @screenWidth * .07 ); }	
	.margint8   { margin-top: ( @screenWidth * .08 ); }		
	.marginr1   { margin-right: ( @screenWidth * .01 ); }
	.marginr2   { margin-right: ( @screenWidth * .02 ); }
	.marginr3   { margin-right: ( @screenWidth * .03 ); }
	.marginr4   { margin-right: ( @screenWidth * .04 ); }	
	.marginr5   { margin-right: ( @screenWidth * .05 ); }	
	.marginr6   { margin-right: ( @screenWidth * .06 ); }	
	.marginr7   { margin-right: ( @screenWidth * .07 ); }	
	.marginr8   { margin-right: ( @screenWidth * .08 ); }		
	.marginb1   { margin-bottom: ( @screenWidth * .01 ); }
	.marginb2   { margin-bottom: ( @screenWidth * .02 ); }
	.marginb3   { margin-bottom: ( @screenWidth * .03 ); }
	.marginb4   { margin-bottom: ( @screenWidth * .04 ); }	
	.marginb5   { margin-bottom: ( @screenWidth * .05 ); }	
	.marginb6   { margin-bottom: ( @screenWidth * .06 ); }	
	.marginb7   { margin-bottom: ( @screenWidth * .07 ); }	
	.marginb8   { margin-bottom: ( @screenWidth * .08 ); }	
}


group:todaysummary inherits=core
{
	
}
```