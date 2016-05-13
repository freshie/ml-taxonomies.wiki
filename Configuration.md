# Configuration
## Application
There are several different elements in the application.xml that allow the application to be configured. This document is located at /roxy/data/configuration.
### siteRootURL
The base path of the application for http calls
### cdnURL
The base path for the cdn content. (images, JavaScript, CSS) This allows for you to have a different domains for your static content
### baseURI
The base URI used for all URIs in the taxonomy
### title
The title of the application. This shows up on the front page and the navicaiton bar
### description
the description of the application. This shows up on the front page under the title 

### defaults
At this point defaults are just used for the default taxonomy.
### Example
`<application>`
 `<!-- base path of the application -->`
 `<siteRootURL>/gte20/</siteRootURL>`
 `<!-- base path of the cdn -->`
 `<cdnURL>/gte20/cdn/</cdnURL>`
 `<!-- The base URI used for all URIs in the taxonomy -->`
 `<baseURI>/gospel-topical-explorer-v2/</baseURI>`

 `<!-- the title of the application. This shows up on the front page and the navicaiton bar !-->`
 `<title>LDS Taxonomies</title>`
 `<!-- the description of the application. This shows up on the front page under the title !-->`
 `<description>A simple tool for managing LDS taxonomies.</description>`

 `<!-- these defaults are used for the for the get-session-field in core/functions -->`
 `<defaults>`
    `<taxonomy>graph</taxonomy>`
    `<taxonomy-title>LDS Knowledge Graph</taxonomy-title>`
    `<taxonomy-path>/gospel-topical-explorer-v2/taxonomies/</taxonomy-path>`
 `</defaults>`

`</application>`

## Menu
The Menu is driven by the Menu.xml file located at /roxy/data/configuration