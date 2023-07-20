The Site-wide search application is a React-based application meant to be embedded on a web page. It is normal to have a search box within the header of the site which sends users to a search results page with the terms the user entered into the search box. The following documents the structure of a valid form to submit the results and the html required to be on the results page.

## Example Form
The following example assumes the search application is embedded on the page at `/search`. This form would live some place like the web sites Header/Banner, so that it appears on every page. The following is a basic form that would take the user to the search results page with the correct keyword. The form *must* use a `GET` method as the React app will be looking for a query parameter named `swKeyword` that contains the search terms.

```html
<form method="get" action="/search" role="search">
  <label for="search-box">Search terms</label>
  <input id="search-box" type="search" name="swKeyword">
  <button type="submit">Search</button>
</form>
```

## HTML To add
The following is the HTML to add to your webpage. Please replace all instances of `'<CHANGEME>'` with your site information.
```html
<div id="NCI-sws-app-root"></div>
<script id="NCI-sws-app-root-js-config" type="text/javascript">
	window.NCI_sws_app_root_js_config = {
		// NCI Digital Platform Analytics Tags. See additional notes.
		analyticsChannel: 'Search',
		analyticsContentGroup: 'Global Search',
		analyticsHandler: 'EddlAnalyticsHandler',
		analyticsPublishedDate: '02/02/2011 - 07:00',
		appId: '@@/DEFAULT_SWS_APP_ID',

		// This is your base hostname. 
		// e.g., 'https://www.cancer.gov'
		baseHost: '<CHANGEME>',

		// This is the path of the page hosting the app.
		// e.g., '/search'
		basePath: '<CHANGEME>',

		// This is the API endpoint for the best bets service. Leave null
		// if you do not want best bets to appear. (You most likely do not
		// want this enabled.)
		bestbetsEndpoint: null,

		// This is the host for the <link rel="canonical"> tag.
		// E.g., 'https://www.cancer.gov'
		canonicalHost: '<CHANGEME>',

		// The page size options to display at the bottom of the results.
		dropdownOptions: [20, 50],

                // The API endpoint for showing Dictionary of Cancer Term definitions
                // with search results.
                glossaryEndpoint: null,

		// The website language. Note: only English and Spanish are supported.
		language: 'en',

		// This is the ID of the div where the app should be loaded.
		rootId: 'NCI-sws-app-root',

		// The search collection being used. For non-www web sites this should
		// be 'doc'.
		searchCollection: 'doc',

		// The base URL of the search API. 
		searchEndpoint: 'https://webapis.cancer.gov/sitewidesearch/v1/',

		// Filter results to those URLs (minus the protocol) beginning
		// with this string. Use 'all' to include all NCI results.
		// e.g., 'www.cancer.gov/nano'
		searchSiteFilter: '<CHANGEME>',

		// The name of the site to append to the meta title
		siteName: 'NCI',

		// The h1 title for the page.
		title: 'Search Results',		
	};
</script>
<script id="NCI-sws-app-root-js-file" src="https://www.cancer.gov/app-modules/sitewide-search-app/sitewide-search-app.v1.4.0/static/js/main.js" type="text/javascript" onload="window.SitewideSearchApp(window.NCI_sws_app_root_js_config)" defer="defer"></script>
```

_**Note:**_ Check the [releases](https://github.com/NCIOCPL/sitewide-search-app/releases) for the most recent version and update the linked version in the last `<script>` tag.


## Additional Notes:
### Accepted Query Parameters for the app
The module expects `GET` method requests to a web page that the application has been added to. The Query parameters the application listens for are:
* `swKeyword` or `swkeyword` - the search terms for the search. This should be a URL encoded string, which a standard HTML `<form method="get">` will do for you.
* `page` - the page of the results, counting starts at 1. (Default: `1`)
* `pageunit` - the number of results per page. (Default: `20`)