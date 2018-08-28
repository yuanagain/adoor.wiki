In this tutorial, we show you how to embed an externally developed widget into a Squarespace site. There are a number of methods:

1. iFrame method
2. External URL method
3. Code injection method

# iFrame Method
*This method offers less flexibility in formatting but is compatible with the most widgets. What this method does in essence is create a minified web browser within your page which pulls a widget from a specified external source.*

1. Select the page you wish to edit, and enter into page editing mode.

![](https://github.com/yuanagain/adoor/blob/master/wiki/editpage.png | width=50)

2. Add an `Embed` element.

![](https://github.com/yuanagain/adoor/blob/master/wiki/selectembed.png)

3. Edit the `Embed` element, and click on the faded `</>` button on the far right of the URL prompt.

![](https://github.com/yuanagain/adoor/blob/master/wiki/editembediframe.png)

4. Enter in the following content:

```
 <iframe 
    src="__YOUR_URL_HERE__" 
    width="100%" 
    height="2000" 
    seamless="seamless" 
    scrolling="no" 
    frameborder="0" 
    allowtransparency="true">
</iframe>

```

where `YOUR_URL_HERE` is the URL of the widget. Note that `width` is given as a percentage of the width of the embedded component's parent container. `height` and/or `width` can be specified as relative percentage values, or as absolute pixel counts. In the example above, we mix and match.


![](https://github.com/yuanagain/adoor/blob/master/wiki/iframe.png)

# External URL

Coming soon

# Code Injection

Coming soon