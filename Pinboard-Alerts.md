### [Back To Home](https://github.com/CityOfPhiladelphia/vue3-pinboard/wiki)

### vue3-pinboard Alerts

### Alerts in the config

There are 3 possible things to put into this section of the config:

* `alertChecks`
* `modal`
* `header`

#### alertChecks

`alertChecks` is where you can set conditions for setting the app into alert mode.

the type `alertHours` lets you set hours in the upcoming week that the app will be in alert mode. (1 = monday, 2 = tuesday, ...).

    alertChecks: [
      {
        type: 'alertHours',
        condition: [
          {
            'day': 1,
            'startTime': '1:00',
            'endTime': '23:59',
          },
        ],
      },
    ],

#### modal

A modal that is popped open when the site is first accessed.

![](https://mapboard-images.s3.amazonaws.com/pinboard/alert-modal_small.JPG)

It will be set to turn on if `enabled` is set to `true`; you can also use enabled to set a condition that resolves to `true` or `false`.

For the `header` and `body` you have to put text in quotes.  If you write html, you therefore have to put the html in quotes, which is a somewhat annoying way to write html.

    modal: {
      enabled: true,
      header: 'Memorial Day Closures',
      body: '\
        <p><b>Food sites are closed on Monday, May 25 with exception of these 5 locations:</b></p>\
        <p><b>Open student meal sites:</b>\
          <ul>\
        <li>Richard Allen Preparatory Charter School, 10-noon</li>\
        <li>Westpark Apartments, 9-noon</li>\
        <li>Raymond Rosen Manor, 9-noon</li>\
          </ul></p>\
        <p><b>Open outdoor meal sites:</b>\
          <ul>\
        <li>Thomas Paine Plaza, 4-5:30 p.m.</li>\
        <li>Philadelphia Parking Authority Lot, 1-3 p.m.</li>\
          </ul></p>\
        <p><b>Sites that normally distribute on Mondays will distribute on Tuesday, May 26 instead.</b></p>\
      ',
    },

#### header

![](https://mapboard-images.s3.amazonaws.com/pinboard/alert-banner_small.jpg)

    header: {
      type: 'alertBanner',
      enabled: function(state) {
        return state.alertResponse === 'alertHours';
      },
      content: '<b>Until further notice:</b> Please call ahead or check hours of operation while business restrictions are still in effect.',
    },

### Custom alerts
