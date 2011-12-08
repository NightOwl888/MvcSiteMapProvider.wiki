<h2>SiteMapTitle</h2>
<p>In some situations, you may want to dynamically change the SiteMap.CurrentNode.Title in an action method. This can be done manually by setting SiteMap.CurrentNode.Title, or by adding the SiteMapTitle action filter attribute.<br /><br />Imagine you are building a blog and want to use the Blog's Headline property as the site map node title. You can use the following snippet:<br /><br /></p>
<div style="color: black; background-color: white;">
<pre>[SiteMapTitle(<span style="color: #a31515;">"Headline"</span>)] 
<span style="color: blue;">public</span> ViewResult Show(<span style="color: blue;">int</span> blogId) { 
   <span style="color: blue;">var</span> blog = _repository.Find(blogIdId); 
   <span style="color: blue;">return</span> blog; 
}
</pre>
</div>
<p><br />You can also use a non-strong typed ViewData value as the site map node title:<br /><br /></p>
<div style="color: black; background-color: white;">
<pre>[SiteMapTitle(<span style="color: #a31515;">"SomeKey"</span>)] 
<span style="color: blue;">public</span> ViewResult Show(<span style="color: blue;">int</span> blogId) { 
   ViewData[<span style="color: #a31515;">"SomeKey"</span>] = <span style="color: #a31515;">"This will be the title"</span>;

   <span style="color: blue;">var</span> blog = _repository.Find(blogIdId); 
   <span style="color: blue;">return</span> blog; 
}
</pre>
</div>
<h2>SiteMapPreserveRouteData</h2>
<p>When creating breadcrumb trails and not using <a href="/wikipage?title=Dynamic%20sitemaps&amp;referringTitle=Action%20Filter%20Attributes">Dynamic sitemaps</a>, chances are route data on the breadcrumb links seems to be "lost". By applying the <em>SiteMapPreserveRouteDataAttribute</em> on an action method, route data of the requested action method is copied into the breadcrumb trail's route data.<br /><br /></p>
<div style="color: black; background-color: white;">
<pre>[SiteMapPreserveRouteData] 
<span style="color: blue;">public</span> ViewResult Show(<span style="color: blue;">int</span> blogId) { 
   <span style="color: green;">// ...</span>
}
</pre>
</div>