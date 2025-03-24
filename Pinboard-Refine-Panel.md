### [Back To Home](https://github.com/CityOfPhiladelphia/vue3-pinboard/wiki)

### vue3-pinboard Refine Panel

The Refine Panel lets a user check a box to refine the locations shown in the Locations Panel and Map Panel.

![](https://mapboard-images.s3.amazonaws.com/pinboard/RefinePanel_Recycling.JPG)
![](https://mapboard-images.s3.amazonaws.com/pinboard/RefinePanel_CovidTesting_2.JPG)

Behind the scenes, there are 5 basic ways it can work:

|type|definition|
|---|---|
|`categoryField_array` (default)|uses a single field of the database, which contains an array of multiple values, to define categories to refine on|
|`categoryField_value`|uses a single field of the database, which contains a single value, to define categories to refine on|
|`multipleFields`|uses multiple fields of the database as the categories, and refining is based on some definition|
|`multipleFieldGroups`|uses groups of fields of the database as the categories, and refining is based on some definition|
|`multipleDependentFieldGroups`|uses groups of fields of the database as the categories, and refining is based on some definition|

To set this in your project, add a refine section to your main.js config.

### categoryField_array

categoryField_array will use a field from your dataset, which contains an array, and create checkbox for every unique value in any array of the dataset.

categoryField_array is the default; you do not HAVE to have this section in your main.js if you want to use it.  Without it, however, you will not be able to define which field should be used as the category field, as you would like this:

    refine: {
      type: 'categoryField_array',
      value: function(item) { return item.attributes.category_type },
    },

The default value for the field (based on the first apps made with vue3-pinboard) is "services_offered".

![immigrant resource finder refine panel](https://mapboard-images.s3.amazonaws.com/pinboard/RefinePanel_Immigrant.JPG)

### categoryField_value

categoryField_value will use a field from your dataset which contains an single value, and create checkbox for every unique value in the dataset.

    refine: {
      type: 'categoryField_value',
      value: function(item) { return item.attributes.category_type },
    },

![food finder refine panel](https://mapboard-images.s3.amazonaws.com/pinboard/RefinePanel_FoodFinder.JPG)

### multipleFields

Using this allows you to refine based on multiple fields in the data, and to set conditions for refining based on the fields' values.

Your code should look like this:

    refine: {
      type: 'multipleFields',
      multipleFields: {
        'Monday': function(item) { return item.attributes.Monday !== null; },
        'Tuesday': function(item) { return item.attributes.Tuesday !== null; },
        'Wednesday': function(item) { return item.attributes.Wednesday !== null; },
        'Thursday': function(item) { return item.attributes.Thursday !== null; },
        'Friday': function(item) { return item.attributes.Friday !== null; },
        'Saturday': function(item) { return item.attributes.Saturday !== null; },
        'Sunday': function(item) { return item.attributes.Sunday !== null; },
      }
    },

![data structure example](https://mapboard-images.s3.amazonaws.com/pinboard/data-path.JPG)

### multipleFieldGroups

Using this allows you to group multiple fields into different groups, and set conditions for each one.

This introduces a complication, in that you may include 2 different groups with options like `Yes` and `No`.  For an app to handle 2 different refine boxes marked `Yes`, you have to include a unique `name` parameter for each category.  So one `Yes` might have the name `referral_yes` and another might be `network_yes`; both boxes can be labeled `Yes`, but the app will handle them by their unique `name` parameters.

Using multipleFieldGroups, your configuration might look like this:

    refine: {
      type: 'multipleFieldGroups',
      multipleFieldGroups: {
        daysOfOperation: {
          'Monday': {
            name: 'day_Monday',
            value: function(item) { return item.attributes.Monday !== null; },
          },
          'Tuesday': {
            name: 'day_Tuesday',
            value: function(item) { return item.attributes.Tuesday !== null; },
          },
          'Wednesday': {
            name: 'day_Wednesday',
            value: function(item) { return item.attributes.Wednesday !== null; },
          },
        },
        access: {
          'Drive thru': {
            name: 'drive_thruwalk_up_driveThru',
            key: 'driveThrough.dt',
            value: function(item) { return [ 'dt', 'both' ].includes(item.attributes.drive_thruwalk_up); },
          },
          'Walk up': {
            name: 'drive_thruwalk_up_walkUp',
            key: 'driveThrough.wu',
            value: function(item) { return [ 'wu', 'both' ].includes(item.attributes.drive_thruwalk_up); },
          },
        },
      },
    },

![covid testing finder refine panel](https://mapboard-images.s3.amazonaws.com/pinboard/RefinePanel_CovidTesting.JPG)

In development is adding radiobutton dependencies that checkboxes can use:

![multiple field groups with dependencies](https://mapboard-images.s3.amazonaws.com/pinboard/multipleFieldGroups_dependencies.PNG)

Radiobuttons are considered "independent" groups, and checkboxes are considered "dependent".  After declaring an independent group, you can use it as the "dependent group" of a dependent group.  (writing this out, I'm realizing this terminology has an issue).

    multipleFieldGroups: {
      population: {
        independent: {
          'adults': {
            unique_key: 'population_adults',
            i18n_key: 'population.pop_ad',
            value: function(item) {
              return 1==1;
            },
          },
          'children': {
            unique_key: 'population_children',
            i18n_key: 'population.pop_ch',
            value: function(item) {
              return 1==1;
            },
          },
        },
      },
      specialty: {
        dependent: {
          'behavioral': {
            unique_key: 'specialty_behavioral',
            i18n_key: 'specialty.behavioral',
            dependentGroups: [ 'population' ],
            value: function(item, dependentServices) {
              if (!dependentServices.length || dependentServices.length == 2) {
                return item.fields.sp_behavioral_ch === 'TRUE' || item.fields.sp_behavioral_ad === 'TRUE';
              } else if (dependentServices.includes('children')) {
                return item.fields.sp_behavioral_ch === 'TRUE';
              } else if (dependentServices.includes('adults')) {
                return item.fields.sp_behavioral_ad === 'TRUE';
              }
            },
          },


### multipleDependentFieldGroups

This has so far only been developed in prototyping improvements to @phila/vue3-pinboard.  This option allows checkboxes that are dependent on radiobuttons within the same column.

![multiple dependent field groups refine panel](https://mapboard-images.s3.amazonaws.com/pinboard/multipleDependentFieldGroups.png)
