# Audit Tests
The site is [http://todolistme.net/](http://todolistme.net/)
The screenshot of the performance at a glance is as below
![](https://github.com/henrykorir/todo-mvc-tdd/blob/master/screenshots/todolistme.PNG)
## Diagnostics
### Positives
* Eliminate render-blocking resources Potential savings of 0 ms
* Properly size images Potential savings of 5 KiB
* Defer offscreen images
* Minify CSS
* Minify JavaScript
* Remove unused CSS
* Efficiently encode images
* Serve images in next-gen formats
* Enable text compression
* Preconnect to required origins
* Initial server response time was short Root document took 440 ms
* Avoid multiple page redirects
* Preload key requests
* Use video formats for animated content
* Remove duplicate modules in JavaScript bundles
* Avoid serving legacy JavaScript to modern browsers
* Avoids enormous network payloads Total size was 651 KiB
* Avoids an excessive DOM size 352 elements
* User Timing marks and measures
* JavaScript execution time 0.7 s
* Minimizes main-thread work 2.0 s
* Minimize third-party usage Third-party code blocked the main thread for 40 ms
* Lazy load third-party resources with facades
* Uses passive listeners to improve scrolling performance
* Avoids document.write()
* Avoid non-composited animations
