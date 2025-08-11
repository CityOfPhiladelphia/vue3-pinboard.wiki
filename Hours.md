### [Back To Home](https://github.com/CityOfPhiladelphia/vue3-pinboard/wiki)

## How to structure hours

Issues with showing time include:

* formatting time correctly (ex. 12:30 p.m., instead of 12:30pm)
* allow querying data by time of day that it is open
* allow specifying when a lunch break will close a location
* allow for specific exceptions to a rule to be shown

The following structure should be used in order to handle those issues:

    "hours_mon_start1": null,
    "hours_mon_end1": null,
    "hours_mon_start2": null,
    "hours_mon_end2": null,
    "hours_mon_exceptions": null,
    "hours_tues_start1": null,
    "hours_tues_end1": null,
    "hours_tues_start2": null,
    "hours_tues_end2": null,
    "hours_tues_exceptions": null,
    "hours_wed_start1": null,
    "hours_wed_end1": null,
    "hours_wed_start2": null,
    "hours_wed_end2": null,
    "hours_wed_exceptions": null,
    "hours_thurs_start1": "10:30",
    "hours_thurs_end1": "12:45",
    "hours_thurs_start2": null,
    "hours_thurs_end2": null,
    "hours_thurs_exceptions": "Open on first and third Thursdays of the month",
    "hours_fri_start1": null,
    "hours_fri_end1": null,
    "hours_fri_start2": null,
    "hours_fri_end2": null,
    "hours_fri_exceptions": null,
    "hours_sat_start1": null,
    "hours_sat_end1": null,
    "hours_sat_start2": null,
    "hours_sat_end2": null,
    "hours_sat_exceptions": null,
    "hours_sun_start1": null,
    "hours_sun_end1": null,
    "hours_sun_start2": null,
    "hours_sun_end2": null,
    "hours_sun_exceptions": null,


