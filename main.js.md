### [Back To Home](https://github.com/CityOfPhiladelphia/vue3-pinboard/wiki)

## main.js configures what your vue3-pinboard app contains

These tables try to cover all parameters needed and optional in main.js.

If you are developing an app, and the information in these tables is incomplete or unclear, an option is to look at the main.js of an established app that uses vue3-pinboard, to see how the parameters were filled out in that app.

Examples include:
* [Food distributions sites app main.js](https://github.com/CityOfPhiladelphia/free-meals-resource-finder/blob/master/src/main.js)
* [Resources for immigrants app main.js](https://github.com/CityOfPhiladelphia/immigrant-resource-finder/blob/master/src/main.js)

Here are tables of keys to parameters, subparameters, and sub-subparameters you can or have to put into your main.js:

|parameter|subparameter|definition|
|---|---|---|
|`anySearch`||true by default, not required. if included and value is false, it will hide the sorting dropdowns from the locations panel.|
|`allowZipcodeSearch`||Allows searching by zipcode.|
|`allowPrint`||Allows printing.|
|`retractableRefine`||Makes the refine panel retractable.|
||||
||||
||||
|`app`||A parameter for setting a few odds and ends about your app.|
|`app`|`logoSrc`|ex: `require('@/assets/oia-logo.png')`, `'https://www.phila.gov/oia/resource-finder/logo.png'`|
|`app`|`logoAlt`|ex: `'City of Philadelphia'`|
|`app`|`type`|This parameter depends on whether your app runs off a single dataSource, or multiple.<br><br>If there is a single dataSource use it's name, if there are multiple dataSources use `compiled`|
|`app`|`title`|The app title is only defined here if you have not enabled i18n.|
|`app`|`subtitle`|The app subtitle is only defined here if you have not enabled i18n.  If you are using i18n, you have to specify here 'i18n', so that if there is no subtitle at all, it can hide the i18n path.|
||||
||||
|`searchBar`||A parameter for configuring the search bar in the app.<br><br>A single search bar to be used for searching addresses, keywords, etc.|
|`searchBar`|`searchTypes`|An array of options for searching, ex. `[ 'address', 'keyword' ]`.  If you use a single value, only that option will be used for searching.|
|`searchBar`|`searchDistance`|The distance, in miles, used for searching by address or zipcode.  Default is 1.|
|`searchBar`|`fuseThreshold`|[Fuse](https://www.fusejs.io/) is used for fuzzy searching.  The lower the value, the less fuzzy the search is.  Default is 0.2|
|`searchBar`|`fuseDistance`|The fuse distance should be set high if the fields used in fuzzy search have very long text.  Default is 100.|
||||
||||
|`tags` (optional)||A parameter for setting up tags if your tags are based on values of multiple fields in your data.  The easier way to do it is to have a field in your data called 'tags' which holds an array of tags.|
|`tags`|`type`|The only reason to put tags here is if you are using type 'fieldValues'|
|`tags`|`tags`|This has to be an array of objects, each representing a field of the data that is used to create a tag.  If the field itself contains only a boolean value and the field name should be the tag, use 'type: boolean'.  If the field contains values that should be used as tags, use 'type: value'. They should look like this:<br><br>{<br>field: 'FORECLOSURE',<br>type: 'boolean',<br>value: 'Foreclosure'<br>},<br>{<br>field: 'SPECIALTY',<br>type: 'value',<br>},|
||||
||||
|`locationInfo` (optional)||A parameter for setting things about the database items (the locations).|
|`locationInfo`|`siteName`|The database field that contains the value used as the name of each location in the Location Panel.<br><br>If the attributes of the locations are at the top level in the database, it can be a simple value.  The default is `organization_name`.<br><br>For any database that has the attributes in a sectioned off part of the database, it should be a function that leads to that location, ex:<br><br>`function(item){ return item.properties.test_location_nameoperator; },`|
|`locationInfo`|`siteNameField`|This has to be a string, and just has to be the field name for the field containing the site name.  It is for making the popups work.  So this would just be `'test_location_nameoperator'` for the example above|
||||
||||
|`refine` (optional)||A parameter for setting up the [Refine Panel](https://github.com/CityOfPhiladelphia/vue3-pinboard/wiki/Pinboard-Refine-Panel)<br><br>|
|`refine`|`type`|there are five options:<br>`'categoryField_array'` (default)<br>`'categoryField_value'`<br>`'multipleFields'`<br>`'multipleFieldGroups'`<br>`'multipleDependentFieldGroups'`|
|`refine`|`columns`|`true` if you want the refine options to be vertical|
|`refine`|`value`|This is for categoryField_array and categoryField_value types|
|`refine`|`multipleFieldGroups`<br>`[groupName]`<br>`'radio'` or `'checkbox'`<br>`unique_key`|This is so that no 2 filters can get mixed up|
|`refine`|`multipleFieldGroups`<br>`[groupName]`<br>`'radio'` or `'checkbox'`<br>`i18n_key`|This is so that the value showing in the refine panel can be translated|
|`refine`|`multipleFieldGroups`<br>`[groupName]`<br>`'radio'` or `'checkbox'`<br>`value`|This is for a function that should return `true` for points that should not be filtered off|
|`refine`|`multipleFieldGroups`<br>`[groupName]`<br>`columns`|If columns is set above, here set the NUMBER of columns.  THIS HAS TO COME AFTER THE `'radio'` or `'checkbox'` SECTION.|
||||
||||
|`hiddenRefine`||used just like `refine.categoryField`.  <br><br>Allows you to filter points out of the data based on a field value, without putting that category in the refine panel as a checkbox.|
||||
||||
|`markerType` (optional)||ex: `'circle-marker'`|
||||
||||
|`circleMarkers` (optional)||a parameter for setting up circle-markers|
|`circleMarkers`|`color`|if all circles should be the same color, ex: `'#FF9D14'`|
|`circleMarkers`|`circleColors`|if circles should have different colors based on sections defined elsewhere in main.js<br>ex:<br>`{'Food Site: #FF9D14', 'Senior Meal Site': '#D67D00',}`|
|`circleMarkers`|`weight`|thickness of border, ex: `0`|
|`circleMarkers`|`radius`|size of circles on a desktop, ex: `8`|
|`circleMarkers`|`mobileRadius`|size of circles on a mobile device, ex: `12`|
||||
||||
|`baseConfig`||a url for a location with more configuration|
||||
||||
|`dataSources`||See [datasources info in the mapboard wiki](https://github.com/CityOfPhiladelphia/mapboard/wiki/dataSources)|
||||
||||
|`footer`||a parameter for excluding the 'How to Use' option from the footer|
|`footer`|`'HowToUse'`|ex: `'false'`|
|`footer`|`'OtherLinks[key].text'`|ex: 'View accessible list of site locations'|
|`footer`|`'OtherLinks[key].link'`|a url|
||||
||||
|`router`||a parameter for setting the router|
|`router`|`enabled`|`true` or `false`.<br><br>This is a somewhat vestigial option in vue3-pinboard, related to how routing works in other @phila frameworks like [mapboard](https://github.com/CityOfPhiladelphia/mapboard) and [layerboard](https://github.com/CityOfPhiladelphia/layerboard).<br><br>You should use `false` for vue3-pinboard apps, as the route is used by the framework automatically for querying.|
||||
||||
|`projection`||if the data uses latlng use `'4326'`, if it uses state-plane use `'3857'`|
||||
||||
|`infoCircles` (optional)||Allows you to put a tool-tip info-circle on any of your refine categories<br><br>!['infoCircles'](https://mapboard-images.s3.amazonaws.com/pinboard/infoCircles.jpg)|
|`infoCircles[one of the refine categories]`<br><br>ex: `infoCircles['Single-stream recycling']`|`html`|You can just put text here.<br><br>If you want to make a more complicated design, you can write out html, but you have to write out html inside of quotes.  If you use multiple lines, add a "\\" at the end of each line:<br><br>'\<div class="full-div">We accept the following items cleaned and dry curbside:\</div>\\<br>\<div class="grid-x">\\<br>\<div class="half-div">\\<br>\<li>Plastic bottles and containers (#1, 2, & 5)\</li>\\<br>\<li>Metal Cans\</li>\\<br>\<li>Glass\</li>\\<br>\</ul>\\<br>\</div>\\<br>\<div class="half-div">\\<br>\<ul>\\<br>\<li>Paper\</li>\\<br>\<li>Cardboard\</li>\\<br>\<li>Cartons\</li>\\<br>\</ul>\\<br>\</div>\\<br>\</div>\\<br>',|
||||
||||
|`alerts`||see [alerts](https://github.com/CityOfPhiladelphia/vue3-pinboard/wiki/Pinboard-Alerts)|
|`alerts.modal`|`enabled`||
|`alerts.modal`|`header`||
|`alerts.modal`|`body`||
|`alerts.header`|`type`|`alertBanner`|
|`alerts.header`|`enabled`||
|`alerts.header`|`content`|only used if not i18nEnabled|
|`alerts.alertChecks`|`type`||
|`alerts.alertChecks`|`condition`||
||||
||||
|`sections` (optional)||a parameter for breaking up data into categories that can be used by other parameters.<br><br>For example, sections can be used by `circleMarkers.circleColors`<br><br>Each one should be an object with parameters like `title`|
|`sections` (inside a section)|`title`|ex: `'Outdoor meal sites'`|
|`sections` (inside a section)|`titleSingular`|ex: `'Outdoor Meal Site'`|
|`sections` (inside a section)|`subsections`|an array of subsections within the section|
||||
||||
|`subsections`||a parameter to use for a map from subsections to sections|
||||
||||
|`holidays`||If a holiday is coming up within a week, and sites list days of the week that they will be open, you can add an array with the upcoming days.  It will move the hours from the holiday to the following day.<br><br>![](https://mapboard-images.s3.amazonaws.com/pinboard/holiday-switch.JPG)|
|`holidays`|`days`|use an array the full names of the days of the week, ex: `[ 'MONDAY' ]`|
|`holidays`|`exceptions`|include an array with the names of the sites that will not be closed on the holidays.<br><br>ex:`['Richard Allen Preparatory Charter School', 'Westpark Apartments'],`|
||||
||||
|`appLink`||used if you want the title of the app to be a link that links the site to a place other than the main site.  This is mostly vestigial.|

the i18n section (optional):

|subparameter to i18n|sub-subparameter|definition|
|---|---|---|
|`enabled`||`true` or `false`|
|`data`||holds messages sub-subparameter|
|`data`|`locale`|ex: 'en-US'|
|`data`|`messages`|holds different sections for different languages|

the map section:

|subparameter to map|sub-subparameter|definition|
|---|---|---|
|`defaultBasemap`||ex: `'pwd'` (Philadelphia Water Dept, our main basemap)|
|`center`||ex: `[ -75.163471, 39.953338 ]` (near city hall)|
