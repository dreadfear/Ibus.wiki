Welcome to the Shinkai wiki!

# Reflow 
 is the web browser process it will recalculating all the element position and geometries of elements in the document 
.Trigger by use resize the windows or javascript  methods involving [computed styled](https://www.w3.org/TR/1998/REC-CSS2-19980512/cascade.html#computed-value)

![reflow time chart](https://developers.google.com/speed/images/reflow-chart.png)

### Resolve:
*  Reduce DOM depth
*  If use complex rendering such as animation  use position absolute or position fixed to accomplish
*  Avoid complex CSS selector  **descendant selectors in particular** require more cpu
## Reference
 [Efficient JavaScript](https://dev.opera.com/articles/efficient-javascript/?page=3)

 [REFLOWS & REPAINTS: CSS PERFORMANCE MAKING YOUR JAVASCRIPT SLOW?](http://www.stubbornella.org/content/2009/03/27/reflows-repaints-css-performance-making-your-javascript-slow/)
***
# 
