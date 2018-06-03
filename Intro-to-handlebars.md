Leafpub templates are built with a simple but powerful template system called [Handlebars](http://handlebarsjs.com/). Handlebars was created in 2010 as superset of the Mustache template system, which popularized the use of curly brackets for placeholders.

<pre><h1>_{{title}}_</h1></pre>

Handlebars builds on this concept by adding simple logic and extensibility through the use of _helpers._ This post will introduce you to the Handlebars syntax and explain how data is made available to page templates.

## Syntax

A Handlebars template is nothing more than an HTML document with one or more Handlebars expressions mixed in. Here's how you might display the post title, featured image, and content in your template:

<pre><h2 class="post-title">  
 _{{title}}_</h2>  

_{{#if image}}  
_    <figure class="featured-image">  
        <img src="...">  
    </figure>  
_{{/if}}_  

<div class="post-content">  
    _{{content}}_  
</div></pre>

Every Handlebars expression is wrapped in curly brackets so they're easy to identify. Each expression can contain either a _property_ or a _helper_.

### Properties

To output a property, simply wrap it in curly brackets:

<pre><h2 class="post-title">  
 _{{title}}_</h2></pre>

**Tip:** With Handlebars, you don't have to worry about escaping HTML. Handlebars takes care of that for you!

Some properties contain a collection (or array) of data. For example, an author property has a name, email address, avatar, bio, etc. To access a specific property in a collection, use a dot:

<pre><div class="author-name">  
    _{{author.name}}_  
</div></pre>

Ok, that covers the very basics of properties. Let's take a look at how helpers work!

### Helpers

Helpers add logic and functionality to your templates. They share a similar syntax to properties, but many also support _arguments_ to pass in data and _attributes_ to change the way helpers work. Handlebars provides some powerful default helpers and Leafpub builds on that foundation by adding a ton of its own custom helpers.

In the previous example, we used an `if` helper to check for the `image` property. This is called a _block helper_ since it has an opening and a closing tag:

<pre>_{{#if image}}  
_    <figure class="featured-image">  
        <img src="...">  
    </figure>  
_{{/if}}_</pre>

In this example, `if` is the helper and `image` is an _argument_. It would read like this in English:

> If the image property contains a value, output this HTML to show the featured image.

Some helpers support attributes. For example, the `date` helper can show the date in a custom format:

<pre><div class="post-date">  
    Posted on _{{date format="%b %e, %Y"}}  
_</div></pre>

In this case, `date` is the helper and `format` is an _attribute._ The syntax for helper attributes is very much the same as that of HTML attributes. You'll also notice that there isn't a closing tag for this one, which means it's not a block helper.

**Tip:** It's important to know that helpers can have both arguments _and_ attributes. Think of it this way: an _argument_ is data that gets passed into a helper, whereas an _attribute_ is a key/value pair typically used to configure the helper.

## Contexts

Now that you have a basic understanding of how to output content into a template, let's talk about where the data for those templates comes from.

### The Root Context

When a webpage is requested, Leafpub determines which template it should use and gathers the appropriate data to render it. The data is provided to the template in what we call the _root context_. For example, here's the data a blog post will receive:

<pre>@root  
  - post  
    - title  
    - content  
    - pub_date  
    - author  
    - image  
    - ...</pre>

Based on that, we can tell that the root context contains a `post` property, which is a collection of data that belongs to the current post. To output the post's title, we can do this:

<pre><h2>_{{@root.post.title}}_</h2></pre>

But that's somewhat long and verbose, and since templates are rendered in the root context by default, we can simply use this instead:

<pre><h2>_{{post.title}}_</h2></pre>

Much better. Keep in mind that the two expressions above are identical — they'll both output the same thing!

### Changing Contexts

Sometimes it's convenient to change from the root context to another context. Using my previous example, I can change to the `@root.post` context using a helper:

<pre>_{{#post}}_  
    <h2>_{{title}}_</h2>  
_{{/post}}_ </pre>

Everything inside the post block will be in the post context (i.e. `@root.post`). That means we can refer to its properties without a prefix now. In this example, the `{{title}}` property will output the value of `@root.post.title`. However, once we reach the end tag `{{/post}}`, we'll be back in the root context again.

This is a really helpful concept when we start working with loops and more complex data sets. For now, just be aware that different contexts exist and you can switch between them in your templates.

## Partials

This is a lot to take in, especially for an introductory post, but partials are a really important concept in Handlebars. A _partial_ is essentially an include file. You can pull it into your template any time using a simple syntax:

<pre>{{> my-partial}}</pre>

This will include `my-partial.hbs` into your template, and all expressions will be evaluated in the context you are currently in.

Partials are really handy for headers, footers, sidebars, and any other content that will be used by more than one template.

## Summary

In this post I talked about the Handlebars syntax, what helpers are and how they work, how data contexts are provided to templates, and how partials can be used to include content fragments into templates.

That should be enough to get you tinkering, but if you'd like to read more about Handlebars, check out the official [Handlebars documentation](http://handlebarsjs.com/) or the [LightnCandy docs](https://github.com/zordius/lightncandy#detail-feature-list) for additional information.