<h2>Overview</h2>
<p>The MvcSiteMapProvider provides different HtmlHelper extension methods which you can use to generate SiteMap-specific HTML code on your ASP.NET MVC views. Here's a list of available HtmlHelper extension methods.</p>
<ul>
<li>Html.MvcSiteMap().Menu() - Can be used to generate a menu </li>
<li>Html.MvcSiteMap().SiteMap() - Can be used to generate a list of all pages in your sitemap </li>
<li>Html.MvcSiteMap().SiteMapPath() - Can be used to generate a so-called "breadcrumb trail" </li>
<li>Html.MvcSiteMap().SiteMapTitle() - Can be used to render the current SiteMap node's title</li>
</ul>
<p>Note that these should be registered in the appropriate Web.config for your view engine.</p>
<h3>Registering MvcSiteMapProvider HtmlHelper functions with Webforms ViewEngine</h3>
<p>In the <em>root Web.config</em> file, add the following under the &lt;pages&gt; element:<br /><br /></p>
<div style="color: black; background-color: white;">
<pre><span style="color: blue;">&lt;</span><span style="color: #a31515;">pages</span><span style="color: blue;">&gt;</span> 
    <span style="color: blue;">&lt;</span><span style="color: #a31515;">controls</span><span style="color: blue;">&gt;</span> 
        <span style="color: green;">&lt;! -- ... --&gt;</span> 
    <span style="color: blue;">&lt;/</span><span style="color: #a31515;">controls</span><span style="color: blue;">&gt;</span> 
    <span style="color: blue;">&lt;</span><span style="color: #a31515;">namespaces</span><span style="color: blue;">&gt;</span> 
        <span style="color: green;">&lt;! -- ... --&gt;</span> 
        <span style="color: blue;">&lt;</span><span style="color: #a31515;">add</span> <span style="color: red;">namespace</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">MvcSiteMapProvider.Web.Html</span><span style="color: black;">"</span> <span style="color: blue;">/&gt;</span> 
        <span style="color: blue;">&lt;</span><span style="color: #a31515;">add</span> <span style="color: red;">namespace</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">MvcSiteMapProvider.Web.Html.Models</span><span style="color: black;">"</span> <span style="color: blue;">/&gt;</span> 
    <span style="color: blue;">&lt;/</span><span style="color: #a31515;">namespaces</span><span style="color: blue;">&gt;</span> 
<span style="color: blue;">&lt;/</span><span style="color: #a31515;">pages</span><span style="color: blue;">&gt;</span>
</pre>
</div>
<h3>Registering MvcSiteMapProvider HtmlHelper functions with Razor ViewEngine</h3>
<p>In the <em>Web.config</em> file under the <em>Views</em> folder, add the following under the &lt;system.web.webPages.razor&gt; element:<br /><br /></p>
<div style="color: black; background-color: white;">
<pre><span style="color: blue;">&lt;</span><span style="color: #a31515;">system.web.webPages.razor</span><span style="color: blue;">&gt;</span>
  <span style="color: green;">&lt;! -- ... --&gt;</span>
  <span style="color: blue;">&lt;</span><span style="color: #a31515;">pages</span> <span style="color: red;">pageBaseType</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">System.Web.Mvc.WebViewPage</span><span style="color: black;">"</span><span style="color: blue;">&gt;</span>
    <span style="color: blue;">&lt;</span><span style="color: #a31515;">namespaces</span><span style="color: blue;">&gt;</span>
      <span style="color: green;">&lt;! -- ... --&gt;</span> 
      <span style="color: blue;">&lt;</span><span style="color: #a31515;">add</span> <span style="color: red;">namespace</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">MvcSiteMapProvider.Web.Html</span><span style="color: black;">"</span> <span style="color: blue;">/&gt;</span> 
      <span style="color: blue;">&lt;</span><span style="color: #a31515;">add</span> <span style="color: red;">namespace</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">MvcSiteMapProvider.Web.Html.Models</span><span style="color: black;">"</span> <span style="color: blue;">/&gt;</span> 
    <span style="color: blue;">&lt;/</span><span style="color: #a31515;">namespaces</span><span style="color: blue;">&gt;</span>
  <span style="color: blue;">&lt;/</span><span style="color: #a31515;">pages</span><span style="color: blue;">&gt;</span>
<span style="color: blue;">&lt;/</span><span style="color: #a31515;">system.web.webPages.razor</span><span style="color: blue;">&gt;</span>
</pre>
</div>
<h2>Customizing rendered output</h2>
<p>All helpers in MvcSiteMapProvider are make use of templates: whenever a node in a menu is to be rendered, a specific partial view is used to render this node. This is based on the idea of <a class="externalLink" href="http://msdn.microsoft.com/en-us/library/ee308450.aspx">templated helpers</a>.<br />The default templates that are used can be found on the <a class="externalLink" href="http://mvcsitemap.codeplex.com/releases">downloads</a> page. Locate them under the <em>Views/DisplayTemplates</em> folder of your project to be able to customize them.</p>
<h3>Available models</h3>
<p>When creating your own templates for MvcSiteMapProvider's helpers, the following model objects are used and can be templated:<br /><br /></p>
<table>
<tbody>
<tr>
<th>HtmlHelper </th><th>Models used </th>
</tr>
<tr>
<td>Html.MvcSiteMap().Menu()</td>
<td><em>MvcSiteMapProvider.Web.Html.Models.MenuHelperModel</em> and <em>MvcSiteMapProvider.Web.Html.Models.SiteMapNodeModel</em></td>
</tr>
<tr>
<td>Html.MvcSiteMap().SiteMap()</td>
<td><em>MvcSiteMapProvider.Web.Html.Models.SiteMapHelperModel</em> and <em>MvcSiteMapProvider.Web.Html.Models.SiteMapNodeModel</em></td>
</tr>
<tr>
<td>Html.MvcSiteMap().SiteMapPath()</td>
<td><em>MvcSiteMapProvider.Web.Html.Models.SiteMapPathHelperModel</em> and <em>MvcSiteMapProvider.Web.Html.Models.SiteMapNodeModel</em></td>
</tr>
<tr>
<td>Html.MvcSiteMap().SiteMapTitle()</td>
<td><em>MvcSiteMapProvider.Web.Html.Models.SiteMapTitleHelperModel</em></td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<h3>Example template</h3>
<p>The following template is an example for rendering a sitemap node represented by the <em>MvcSiteMapProvider.Web.Html.Models.SiteMapNodeModel</em> model.<br /><br /></p>
<div style="color: black; background-color: white;">
<pre><span style="background-color: yellow;">&lt;%</span><span style="color: blue;">@</span> <span style="color: #a31515;">Control</span> <span style="color: red;">Language</span><span style="color: blue;">=</span><span style="color: blue;">"C#"</span> <span style="color: red;">Inherits</span><span style="color: blue;">=</span><span style="color: blue;">"System.Web.Mvc.ViewUserControl&lt;MvcSiteMapProvider.Web.Html.Models.SiteMapNodeModel&gt;"</span> <span style="background-color: yellow;">%&gt;</span>
<span style="background-color: yellow;">&lt;%</span><span style="color: blue;">@</span> <span style="color: #a31515;">Import</span> <span style="color: red;">Namespace</span><span style="color: blue;">=</span><span style="color: blue;">"System.Web.Mvc.Html"</span> <span style="background-color: yellow;">%&gt;</span>

<span style="background-color: yellow;">&lt;%</span> <span style="color: blue;">if</span> (Model.IsCurrentNode &amp;&amp; Model.SourceMetadata[<span style="color: #a31515;">"HtmlHelper"</span>].ToString() != <span style="color: #a31515;">"MvcSiteMapProvider.Web.Html.MenuHelper"</span>)  { <span style="background-color: yellow;">%&gt;</span>
    <span style="background-color: yellow;">&lt;%=</span>Model.Title <span style="background-color: yellow;">%&gt;</span>
<span style="background-color: yellow;">&lt;%</span> } <span style="color: blue;">else</span> <span style="color: blue;">if</span> (Model.IsClickable) { <span style="background-color: yellow;">%&gt;</span>
    <span style="color: blue;">&lt;</span><span style="color: #a31515;">a</span> <span style="color: red;">href</span><span style="color: blue;">=</span><span style="color: blue;">"&lt;%=Model.Url %&gt;"</span><span style="color: blue;">&gt;</span><span style="background-color: yellow;">&lt;%=</span>Model.Title <span style="background-color: yellow;">%&gt;</span><span style="color: blue;">&lt;/</span><span style="color: #a31515;">a</span><span style="color: blue;">&gt;</span>
<span style="background-color: yellow;">&lt;%</span> } <span style="color: blue;">else</span> { <span style="background-color: yellow;">%&gt;</span>
    <span style="background-color: yellow;">&lt;%=</span>Model.Title <span style="background-color: yellow;">%&gt;</span>
<span style="background-color: yellow;">&lt;%</span> } <span style="background-color: yellow;">%&gt;</span>
</pre>
</div>
<h2>Known performance issues and the solution</h2>
<p>A performance degradation may be noticed working with HtmlHelper functions from Visual Studio. This is because during debugging, no caching occurs internally in ASP.NET MVC regarding view rendering. The solution to this is running the application in release mode or changing Web.config to run under release mode:<br /><br /></p>
<div style="color: black; background-color: white;">
<pre><span style="color: blue;">&lt;</span><span style="color: #a31515;">compilation</span> <span style="color: red;">debug</span><span style="color: blue;">=</span><span style="color: black;">"</span><span style="color: blue;">false</span><span style="color: black;">"</span><span style="color: blue;">&gt;</span>
</pre>
</div>
<p><br />See <a class="externalLink" href="http://codeclimber.net.nz/archive/2009/04/22/how-to-improve-htmlhelper.renderpartial-performances-donrsquot-run-in-debug-mode.aspx">Simone Chiaretta's blog</a> for a detailed explanation on this.</p>