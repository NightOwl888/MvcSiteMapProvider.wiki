## SiteMapTitle 
In some situations, you may want to dynamically change the SiteMap.CurrentNode.Title in an action method. This can be done manually by setting SiteMap.CurrentNode.Title, or by adding the SiteMapTitle action filter attribute.

Imagine you are building a blog and want to use the Blog's Headline property as the site map node title. You can use the following snippet:<br>

```csharp
[SiteMapTitle("Headline")] 
public ViewResult Show(int blogId) { 
   var blog = _repository.Find(blogIdId); 
   return View(blog); 
}
```
<br>
You can also use a non-strong typed ViewData value as the site map node title:<br>

```csharp
[SiteMapTitle("SomeKey")] 
public ViewResult Show(int blogId) { 
   ViewData["SomeKey"] = "This will be the title";

   var blog = _repository.Find(blogIdId); 
   return View(blog); 
}
```
<br>
## SiteMapPreserveRouteData

When creating breadcrumb trails and not using [Dynamic sitemaps](Dynamic-sitemaps), chances are route data on the breadcrumb links seems to be "lost". By applying the *SiteMapPreserveRouteDataAttribute* on an action method, route data of the requested action method is copied into the breadcrumb trail's route data.<br>

```csharp
[SiteMapPreserveRouteData] 
public ViewResult Show(int blogId) { 
   // ...
}
```