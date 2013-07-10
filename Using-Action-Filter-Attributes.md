### SiteMapTitle 
In some situations, you may want to dynamically change the SiteMaps.Current.CurrentNode.Title in an action method. This can be done manually by setting SiteMaps.Current.CurrentNode.Title, or by adding the SiteMapTitle action filter attribute.

Imagine you are building a blog and want to use the Blog's Headline property as the site map node title. You can use the following snippet:<br>

```csharp
[SiteMapTitle("Headline")] 
public ViewResult Show(int blogId) { 
   var blog = _repository.Find(blogId); 
   return View(blog); 
}
```
<br>
You can also use a non-strong typed ViewData value as the site map node title:<br>

```csharp
[SiteMapTitle("SomeKey")] 
public ViewResult Show(int blogId) { 
   ViewData["SomeKey"] = "This will be the title";

   var blog = _repository.Find(blogId); 
   return View(blog); 
}
```
<br/>
There is also a Target property that allows you to set the title of the parent of the current node.

```csharp
[SiteMapTitle("Headline")]
[SiteMapTitle("Category", Target = AttributeTarget.ParentNode)]
public ViewResult Show(int blogId) { 
   var blog = _repository.Find(blogId);

   // Headline and Category are string properties of 
   // the blog model object.
   return View(blog); 
}
```

### SiteMapPreserveRouteData

By default, only the _controller_, _action_, and (optionally) _area_ parameters are "known" by the MvcSiteMapProvider. Applying a *SiteMapPreserveRouteDataAttribute* to the action method will automatically copy any route values that are defined in the route to the sitemap node's RouteValues property. Only after parameters are copied from the current request are they considered when determining the current node.
<br>

```csharp
[SiteMapPreserveRouteData] 
public ViewResult Show(int blogId) { 
   // ...
}
```
In the example above, the blogId will be copied into the node's RouteValues property before determining whether the node matches the current request.

> **Note:** SiteMapPreserveRouteDataAttribute cannot be used in conjunction with dynamic nodes.