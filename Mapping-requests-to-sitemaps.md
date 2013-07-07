There are many reasons why you might want to have more than one sitemap in an application. Some of these reasons include:

* Multi-tenant websites
* Differing security requirements per user or group

In general, there are times when you need to ensure that an HTTP request gets mapped to a specific sitemap. With the power of DI, we have built a framework that allows you to do just that without making any assumptions about your specific requirements.

As a tangible example, let's say you want to make a 2-tenant web application that has 2 sitemaps and we want all of the traffic from www.somewhere.com to go to one sitemap and all of the traffic from www.nowhere.com to go to the other sitemap.

### ISiteMapCacheKeyGenerator

First of all, take a look at the default implementation of ISiteMapCacheKeyGenerator.

```csharp
using System;
using System.Text;
using MvcSiteMapProvider.Web.Mvc;

namespace MvcSiteMapProvider.Caching
{
    /// <summary>
    /// The default cache key generator. This class generates a unique cache key for each 
    /// DnsSafeHost.
    /// </summary>
    public class SiteMapCacheKeyGenerator
        : ISiteMapCacheKeyGenerator
    {
        public SiteMapCacheKeyGenerator(
            IMvcContextFactory mvcContextFactory
            )
        {
            if (mvcContextFactory == null)
                throw new ArgumentNullException("mvcContextFactory");
            this.mvcContextFactory = mvcContextFactory;
        }

        protected readonly IMvcContextFactory mvcContextFactory;

        #region ISiteMapCacheKeyGenerator Members

        public virtual string GenerateKey()
        {
            var context = mvcContextFactory.CreateHttpContext();
            var builder = new StringBuilder();
            builder.Append("sitemap://");
            builder.Append(context.Request.Url.DnsSafeHost);
            builder.Append("/");
            return builder.ToString();
        }

        #endregion
    }
}
```

This interface controls the number of sitemaps that are cached. Each unique value that is returned from GenerateKey will cause a new cache to be created.

As you can see, the default implementation does exactly what we want - we need 1 sitemap per DnsSafeHost, or domain name. But it is important to understand that you don't necessarily have to map the request this way - you can create a custom implementation of ISiteMapCacheKeyGenerator that contains the necessary logic to meet your requirements, and then inject it via DI.

### ISiteMapBuilderSet

Next, to meet our requirements, we need to create 2 sitemaps using different logic. Let's just say for this example we want to make each sitemap based on a separate XML file, however we could just as well implement ISiteMapBuilder and pull this information from a database if we wanted to.

