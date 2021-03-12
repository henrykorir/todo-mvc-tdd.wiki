The site is [http://todolistme.net/](http://todolistme.net/)
The screenshot of the performance at a glance is as below
![](https://github.com/henrykorir/todo-mvc-tdd/blob/master/screenshots/todolistme.PNG)
## Performance Diagnostics
> pitfalls
* First Contentful Paint takes 1.4s
* Time to Interactive 4.3 s
* Speed Index takes 3.0 s
* Total Blocking Time takes 320 ms
* Largest Contentful Paint takes 3.2 s
* Cumulative Layout Shift takes 0.313
The above statistics are bottleneck to the performance of the competitor's app
> Positives
* Properly size images Potential savings of 5 KiB
* Defer offscreen images
* Minify CSS
* Minify JavaScript
* Remove unused CSS
* Efficiently encode images
* Serve images in next-gen formats
* Enable text compression
* Preconnect to required origins Potential savings of 120 ms
* Initial server response time was short Root document took 460 ms
* Avoid multiple page redirects
* Preload key requests
* Use video formats for animated content
* Removed duplicate modules in JavaScript bundles
* Avoid serving legacy JavaScript to modern browsers
* Preload Largest Contentful Paint image Potential savings of 40 ms
* Avoids enormous network payloads Total size was 985 KiB
* Avoids an excessive DOM size 356 elements
* User Timing marks and measures
* JavaScript execution time 1.2 s
* Lazy load third-party resources with facades
* Uses passive listeners to improve scrolling performance
* Avoids document.write()

The performance diagnostic of the competitor app provides insights that are key in scaling our app. From the performance, we get to know areas of addition, omission, and improvement. Therefore,the positives of the competitor app are the candidates to be implemented in future when considering scaling our app.
