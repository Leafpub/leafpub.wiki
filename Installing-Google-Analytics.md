Google Analytics is a great, free tool you can use to gather all sorts of anonymous information about your visits. This tutorial will show you how to install Google Analytics tracking code on your Leafpub website — no programming required.

## Get Your Tracking Code

The first step is to get your tracking code from [Google Analytics](http://www.google.com/analytics/). It will look something like this:

<pre><script>  
 (function(i,s,o,g,r,a,m){i['GoogleAnalyticsObject']=r;i[r]=i[r]||function(){  
 (i[r].q=i[r].q||[]).push(arguments)},i[r].l=1*new Date();a=s.createElement(o),  
 m=s.getElementsByTagName(o)[0];a.async=1;a.src=g;m.parentNode.insertBefore(a,m)  
 })(window,document,'script','https://www.google-analytics.com/analytics.js','ga');  

 ga('create', 'UA-XXXXXXX-XX', 'auto');  
 ga('send', 'pageview');  

</script></pre>

If you're new to this, first you'll want to create a [Google Analytics property](https://support.google.com/analytics/answer/1008080), then you'll be able to [get your tracking code](https://support.google.com/analytics/answer/1008080).

## Install the Tracking Code

Now for the easy part. Navigate to _Settings > Advanced_ and look for the _Custom Code_ section. Paste your tracking code into the box for `{{leafpub_foot}}`.

![custom-code.png](content/uploads/2016/07/custom-code.png)

That's it! Hit _Save_ and you're done. Now all the pages on your website will have the tracking code installed and data will start flowing to Google Analytics.