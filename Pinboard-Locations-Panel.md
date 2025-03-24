### [Back To Home](https://github.com/CityOfPhiladelphia/vue3-pinboard/wiki)

### vue3-pinboard Locations Panel

The Locations panel shows info about the pins on the map.

You can set which field of the data is the name of the ExpandCollapse by adding locationsSlots.title to your [main.js](https://github.com/CityOfPhiladelphia/vue3-pinboard/wiki/main.js) config:

    title: function(state, item) {
      return item.attributes.testing_location_nameoperator;
    }

see more about [main.js](https://github.com/CityOfPhiladelphia/vue3-pinboard/wiki/main.js).
