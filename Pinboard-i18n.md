### [Back To Home](https://github.com/CityOfPhiladelphia/vue3-pinboard/wiki)

### vue3-pinboard i18n

When you use the vue3-pinboard framework, a system for displaying translations of your site is built in.

#### Enabling i18n

To use i18n, in your main.js, include a section called i18n, include a parameter called `enabled`, and set it to `true`:

    i18n: {
      enabled: true,
      ...

This will add the [@phila/phila-ui](https://www.npmjs.com/package/@phila/phila-ui) [Language Selector](https://d1m9pvzdejpqbs.cloudfront.net/components/LangSelector) component to your header:

![Language Selector](https://mapboard-images.s3.amazonaws.com/pinboard/i18n_dropdown.PNG)

#### Built-in i18n config

Anywhere that vue3-pinboard has a built-in place for text that should change with the language selection, a built-in set of values is included in vue3-pinboard for the following languages:

* English
* Spanish
* Chinese
* Vietnamese
* Russian
* French

For instance, in mobile mode a button appears for switching back and forth between "View map" and "View list".

* View map:

![](https://mapboard-images.s3.amazonaws.com/pinboard/ViewMap.JPG)

* View list:

![](https://mapboard-images.s3.amazonaws.com/pinboard/ViewList.JPG)

Because this button is built-in to vue3-pinboard, the built-in i18n functionality of vue3-pinboard includes text for these buttons for the 6 languages listed above.

* View map:

![](https://mapboard-images.s3.amazonaws.com/pinboard/SpanishViewMap.JPG)

* View list:

![](https://mapboard-images.s3.amazonaws.com/pinboard/SpanishViewList.JPG)

The built-in i18n info includes this section for each language:

    viewMap: 'View map',
    viewList: 'View list',

Where translations are included for each of the default languages:

    viewMap: 'Ver mapa',
    viewList: 'Ver lista',

#### Further i18n config

Because the design of your app is configurable, you will add your own text and sections with text that you will want translated.

|variable|definition or possible values|
|---|---|
|`app.title`|the app's title|
|`app.subtitle`|the app's subtitle|
