<p>In some situations, nodes should be visible in the breadcrumb trail but not in a complete sitemap. This can be solved using the concept of <em>ISiteMapNodeVisibilityProvider</em>, that can be specified globally for every node in the sitemap or granularly on a specific sitemap node.<br /><br />It is possible to implement your own <em>ISiteMapNodeVisibilityProvider</em>, as is done in the sample application. There is also a standard <em>FilteredSiteMapNodeVisibilityProvider</em>, which filters sitemap node visibility based on the control that is currently rendering the sitemap node.</p>
<h2>Using <em>FilteredSiteMapNodeVisibilityProvider</em></h2>
<p>In order to make use of <em>FilteredSiteMapNodeVisibilityProvider</em>, the following steps should be taken:</p>
<ul>
<li>1. Modify Web.config and set the attributesToIgnore attribute to contain "visibility", like so:</li>
</ul>
<div style="color: black; background-color: white;">
<pre><span style="color: blue;">&lt;</span><span style="color: #a31515;">siteMap</span> <span style="color: red;">defaultProvider</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">MvcSiteMapProvider</span><span style="color: black;">"</span> <span style="color: red;">enabled</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">true</span><span style="color: black;">"</span><span style="color: blue;">&gt;</span> 
  <span style="color: blue;">&lt;</span><span style="color: #a31515;">providers</span><span style="color: blue;">&gt;</span> 
    <span style="color: blue;">&lt;</span><span style="color: #a31515;">clear</span> <span style="color: blue;">/&gt;</span> 
    <span style="color: blue;">&lt;</span><span style="color: #a31515;">add</span> <span style="color: red;">name</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">MvcSiteMapProvider</span><span style="color: black;">"</span> 
         <span style="color: red;">type</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">MvcSiteMapProvider.DefaultSiteMapProvider, MvcSiteMapProvider</span><span style="color: black;">"</span> 
         <span style="color: red;">...</span>
         <span style="color: red;">attributesToIgnore</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">visibility</span><span style="color: black;">"</span> 
         <span style="color: red;">...</span>
         <span style="color: blue;">/&gt;</span> 
  <span style="color: blue;">&lt;/</span><span style="color: #a31515;">providers</span><span style="color: blue;">&gt;</span> 
<span style="color: blue;">&lt;/</span><span style="color: #a31515;">siteMap</span><span style="color: blue;">&gt;</span>
</pre>
</div>
<ul>
<li>2. If the <em>FilteredSiteMapNodeVisibilityProvider</em> should be used globally for all nodes in the sitemap, modify Web.config and set the siteMapNodeVisibilityProvider attribute to "MvcSiteMapProvider.FilteredSiteMapNodeVisibilityProvider, MvcSiteMapProvider". Here's an example:</li>
</ul>
<div style="color: black; background-color: white;">
<pre><span style="color: blue;">&lt;</span><span style="color: #a31515;">siteMap</span> <span style="color: red;">defaultProvider</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">MvcSiteMapProvider</span><span style="color: black;">"</span> <span style="color: red;">enabled</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">true</span><span style="color: black;">"</span><span style="color: blue;">&gt;</span> 
  <span style="color: blue;">&lt;</span><span style="color: #a31515;">providers</span><span style="color: blue;">&gt;</span> 
    <span style="color: blue;">&lt;</span><span style="color: #a31515;">clear</span> <span style="color: blue;">/&gt;</span> 
    <span style="color: blue;">&lt;</span><span style="color: #a31515;">add</span> <span style="color: red;">name</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">MvcSiteMapProvider</span><span style="color: black;">"</span> 
         <span style="color: red;">type</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">MvcSiteMapProvider.DefaultSiteMapProvider, MvcSiteMapProvider</span><span style="color: black;">"</span> 
         <span style="color: red;">...</span>
         <span style="color: red;">attributesToIgnore</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">visibility</span><span style="color: black;">"</span> 
         <span style="color: red;">...</span>
         <span style="color: red;">siteMapNodeVisibilityProvider</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">MvcSiteMapProvider.FilteredSiteMapNodeVisibilityProvider, MvcSiteMapProvider</span><span style="color: black;">"</span>
         <span style="color: blue;">/&gt;</span> 
  <span style="color: blue;">&lt;/</span><span style="color: #a31515;">providers</span><span style="color: blue;">&gt;</span> 
<span style="color: blue;">&lt;/</span><span style="color: #a31515;">siteMap</span><span style="color: blue;">&gt;</span>
</pre>
</div>
<ul>
<li>3. For every node, specify the visibility attribute. Here's an example:</li>
</ul>
<div style="color: black; background-color: white;">
<pre><span style="color: blue;">&lt;</span><span style="color: #a31515;">mvcSiteMapNode</span> <span style="color: red;">title</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">Administration</span><span style="color: black;">"</span> <span style="color: red;">area</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">Admin</span><span style="color: black;">"</span> <span style="color: red;">clickable</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">false</span><span style="color: black;">"</span> <span style="color: red;">visibility</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">SiteMapPathHelper,!*</span><span style="color: black;">"</span> <span style="color: blue;">/&gt;</span>
</pre>
</div>
<p><br />The visibility attribute can contain a comma-separated list of controls in which the sitemap node should be rendered or not. These are processed left-to-right and can be inverted using an exclamation mark. Here's a break down of the above example:<br /><br /></p>
<table>
<tbody>
<tr>
<th>Directive </th><th>Meaning </th>
</tr>
<tr>
<td>SiteMapPathHelper</td>
<td>The node is visible in the SiteMapPathHelper.</td>
</tr>
<tr>
<td>!*</td>
<td>The node is invisible in any other control.</td>
</tr>
</tbody>
</table>
<p><br /><br />Note that an implicit * (The node is visible in any control) is added at the end of the list.</p>