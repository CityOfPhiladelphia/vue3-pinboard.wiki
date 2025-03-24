### [Back To Home](https://github.com/CityOfPhiladelphia/vue3-pinboard/wiki)

### vue3-pinboard Development Notes

For adjustments to how the refine panel works, use the filterPoints() function of App.vue.

How the keyword search works:
* it adds `?keyword=YOUR-SEARCH-TERM` to the url
* it uses @phila/vue-datafetch $controller handleSearchFormSubmit to clear the data and initializeStatuses.
* Then it exits handleSearchFormSubmit.  This is HARD-CODED into @phila/vue-datafetch:

    if(searchCategory === "keyword") {
      return;
    }
