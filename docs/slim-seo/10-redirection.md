---
title: Redirection
---

Redirection is an important feature, which helps you to redirect broken pages, unimportant pages, or old URLs to existing working URLs. You can also use this feature to monitor 404 pages and create redirection rules for them.

## Creating a redirect

Go to **Settings > Slim SEO** and select the **Redirection** tab, then click the **Add Redirect** button:

![add a new redirect](https://imgur.elightup.com/3Ma54kd.png)

A new popup will appear that lets you enter the redirect details:

![redirect settings](img/redirection-settings.webp)

After entering the redirect details, click the **Add Redirect** button to finish. After that, the redirect will appear in the redirect table.

Below are the explanations of each setting for a redirect.

Settings|Description
---|---
Type|Redirection type. See the **Redirection type** section below for details.
From URL|The URL you want to redirect. You can set a rule for an exact URL, or if it contains a text. See the **Matching URLs** section below for details.
To URL|The destination URL that you want to redirect to.
Note|Something that reminds you about this redirection rule.
Enable|Whether this redirect is active or not. If not active, no redirections will be performed.
Ignore parameters|Turn ON if you do not need the requested URL to have the querystring parameters matched with the From URL.
Pass parameters|Turn ON to add the query string parameters of the requested URL (such as UTM tags) to the To URL. See the **Passing query parameters** section below for details.

### Redirect type

The redirect type indicates which HTTP header is returned to browsers or search engines when a URL is redirected. Each HTTP header has its meaning, which can let search engines understand its purpose. Below is the list of redirect types:

- **301 Moved Permanently**: this is a permanent redirect that passes full link equity (ranking power) to the redirected page. In most instances, the 301 redirect is the best method for implementing redirects on a website.
- **302 Found**: is used when the URL is changed temporarily.
- **307 Temporarily Redirect**: it is the HTTP 1.1 successor of the 302 redirect. Major crawlers treat it like a 302 in most cases. It is useful when content is really moved only temporarily (such as during maintenance) AND the server has already been identified by the search engines as 1.1 compatible. Since it is essentially impossible to determine whether the search engines have identified a page as compatible, it is generally best to use a 302 redirect for content that has been temporarily moved.
- **410 Content Deleted**: tells the search engines that the content is gone. If users visit this URL (without redirects), they will see a not found page. It is useful for pages that you deleted on your website.
- **451 Content Unavailable for Legal Reasons**: it is useful when you are ordered by a judge to delete a page or if you get a notice and takedown request. This tells search engines that there was a post here and that you wanted to fulfill this request, but you cannot for legal reasons.

### Passing query parameters

When you redirect a campaign URL, you often want to keep its tracking parameters, such as `utm_source` or `utm_campaign`. To do that, turn ON **Pass query string parameters to the destination URL**.

The two options for query parameters work separately:

- **Ignore parameters** controls the matching: if it is ON, the plugin does not use the query parameters when it compares the requested URL with the From URL.
- **Pass parameters** controls the destination: if it is ON, the plugin adds the query parameters of the requested URL to the To URL.

For **Exact Match** and **End With**, a requested URL with query parameters (such as `old-post/?utm_source=facebook`) does not match `old-post`. Thus, for these conditions, turn ON both options.

Example: you redirect `old-post` to `https://example.com/new-post/` with both options ON. A visitor opens:

```text
https://example.com/old-post/?utm_source=facebook&utm_campaign=sale
```

The visitor goes to:

```text
https://example.com/new-post/?utm_source=facebook&utm_campaign=sale
```

Some notes:

- The option is not available for **Regex** redirects (use `$1` in the To URL instead) and for **410** redirects.
- If the To URL already has query parameters, the plugin keeps them and adds the new parameters after them. For example, `new-post/?ref=promo` becomes `new-post/?ref=promo&utm_source=facebook`.
- If a parameter is in both URLs, the plugin uses the value in the To URL.
- The plugin passes **all** parameters, not only UTM tags. If the To URL is on another website, that website gets all the parameters too.

### Matching URLs

The plugin treats the following URLs the same:

```text
http(s)://domain.com/path/to/url
http(s)://domain.com/path/to/url/
/path/to/url
/path/to/url/
path/to/url
path/to/url/
```

All these formats will be converted to a standard format of `path/to/url`. The process of converting a URL to a standard format is called **normalization**. It is used to compare and match the from URL and the requested URL.

Besides, you can select how the plugin matches the URL:

- **Exact Match**: the requested URL must be the same as the entered URL.
- **Contain**: the requested URL must contain the entered value.
- **Start With**: the requested URL must start with the entered value.
- **End With**: the requested URL must end with the entered value.
- **Regex**: the requested URL must match the entered value using a regular expression.

## Export/Import Redirects

You can export your redirects in CSV format by using the **Export** button.

![export redirect](img/redirection-export-import.webp)

You can import your redirects by using the **Import** button.

A new popup with instructions will appear that lets you upload the CSV file.

Please note that your CSV file must have a header row and 8 columns as follows. The last column (**Pass Parameters**) is optional, so CSV files with 7 columns still work:

Column name|Data type|Description|Possible values|Sample
---|---|---|---|---
Type|Number|Redirect type is used to forward one URL to another|301, 302, 307, 410|301
Condition|String|Condition is used for matching URL to redirect|exact-match,contain,start-with,end-with,regex|exact-match
From|String|URL to redirect||old-post
To|String|Destination URL||https://example.com/new-post/
Note|String|Something to remind you about the redirects||
Enable|Number|Is the redirect enabled?|0, 1|1
Ignore Parameters|Number|Ignore URL's parameters if URL has parameters|0, 1|0
Pass Parameters|Number|Add the requested URL's parameters to the destination URL. Not used for regex or 410 redirects|0, 1|0

You can also click **Download sample CSV file** to get a sample file and use it to fill up your redirects.

## Monitoring 404 pages

A wonderful feature of Slim SEO is that the plugin helps you **monitor 404 pages and create redirects for them**. This helps you provide alternative content to users by redirecting them to the correct page if they enter a wrong URL, and thus increase the user experience. It also helps if you shared a wrong URL or deleted some content that no longer exists.

### Enabling 404 logs

To enable 404 logging, go to the **Settings** tab and select **Enable 404 logs**:

![enable to log 404 pages](https://imgur.elightup.com/s1sjmOf.png)

After clicking the **Save Changes** button, you will see the **404 Logs** tab, where you can see all 404 pages.

![list of 404 pages](https://imgur.elightup.com/xaZatgU.png)

Each 404 page has the following details:

Name|Description
---|---
URL|The 404 URL that users visit.
Hit|The number of visits that URL has.
Created at|The first time the URL is visited.
Updated at|The last time the URL is visited.
Actions|Actions you can do for this URL. Here you can add a redirect for it or delete it.

The plugin allows you to **sort the table** by "hit", "created at", and "updated at" columns.

### Creating redirects for 404 pages

When a URL is visited many times, it is best to create a redirect for it. To do that, click the **Add Redirect icon** in the **Actions** column.

![add a redirect for a 404 link](https://imgur.elightup.com/PRu4tcZ.png)

A popup will appear that helps you to create a redirect. It is similar to adding a redirect manually, except that the **From URL** is **auto filled by the 404 URL**.

![enter redirect details for a 404 link](https://imgur.elightup.com/kywAzvB.png)

Enter the **To URL** and click the **Add Redirect** button to finish.

### Deleting the 404 log table in the database

When enabling 404 logs, the plugin will create a table in the database to store the 404 URL details. If you do not want to log 404, then you might want to delete this table to keep your database clean. To do that, click the **Delete 404 logs table**:

![delete 404 log table](https://imgur.elightup.com/9GUH8G7.png)

:::info

This option is visible only **after** you enable 404 logs, which means the table has been created.

:::

## Auto redirection

Auto redirection helps you redirect some URLs that have low value to users, or in some cases, are not needed at all. Redirecting them to other URLs helps you remove duplicated content on your website. Slim SEO does this automatically without any settings.

### Attachment pages to files

When you upload any file to WordPress, WordPress creates an attachment page for that file. This page provides very little information about the file and the page looks quite empty. As search engines already index the files, allowing attachment pages to be indexed makes duplicated content and increases the bounce rate. It is better to disable the attachment pages.

Without any configuration from users, Slim SEO will help you to **disable the attachment pages automatically** and **redirect them to the file URLs**. Users will see the real file and thus, no empty pages.

### Author pages to the homepage

If the website **has only one author**, then the author page is almost the same as the blog page or homepage. Indexing the author page makes duplicated content and provides no value to the users. So **Slim SEO auto redirects this author page to the homepage**.

Another case is if **authors have no posts**, their page will be empty. Thus, indexing them is bad for SEO. In this case, **Slim SEO also redirects these pages to the homepage**.

## Other redirection settings

Besides manual and auto redirections, the plugin provides some settings for other usual redirections. You can find these settings under the **Settings** tab.

![other redirection settings](https://imgur.elightup.com/eMl4gpJ.png)

Setting|Description
---|---
Force trailing slash|Ensures all URLs on your site have the same format, with or without trailing slash (`/`), and redirects the other format to the correct one.
Redirect www|Helps you to redirect non-www to www or vice-versa.
Auto delete 404 logs|Automatically delete old logs after a specific time (a week, a month).
Redirect all 404 URLs|Redirects all 404 URLs to your homepage or a specific URL. Note that if you already have a redirect for a 404 URL, then that redirect will take a higher priority and will be used.

## Hooks

Slim SEO provides a filter for developers to skip a redirect. It is useful if you want to programmatically enable or disable a redirect:

```php
add_filter( 'slim_seo_redirection_skip', function( bool $redirect, string $request_url ) {
	// Skip redirect for admins.
	if ( current_user_can( 'manage_options' ) ) {
		return true;
	}
	return $redirect;
}, 10, 2 );
```
