<p>In some cases, defining a sitemap node in code is more convenient than defining it in a sitemap xml file. To do this, decorate an action method with the MvcSiteMapNodeAttribute attribute. For example:<br /><br /></p>
<div style="color: black; background-color: white;">
<pre><span style="color: green;">// GET: /Checkout/Complete </span>
[MvcSiteMapNodeAttribute(Title = <span style="color: #a31515;">"Checkout complete"</span>, ParentKey = <span style="color: #a31515;">"Checkout"</span>)] 
<span style="color: blue;">public</span> ActionResult Complete(<span style="color: blue;">int</span> id) 
{ 
    <span style="color: green;">// ... </span>
}
</pre>
</div>
<p><br />Note that the ParentKey property should be specified to ensure the MvcSiteMapProvider can determine the hierarchy for all nodes. Only one node can exist without a ParentKey defined. This node will be used as the parent node for all others.</p>