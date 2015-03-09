As a part of the AQ+ project we will be providing a Raspberry Pi based display station to a number of community hubs to visualise and disseminate civic open data, particularly around the Air Quality agenda.

Although we do not wish to constrain the ideas of the hack day, it would be ideal if the outputs of the hack event were compatible with the general infrastructure AQ+ is providing. We're happy to work with hack outputs after the event to integrate work, but if attendees can be mindful of the constraints we are working to that would be ideal.

The display stations will be based around the Aidafruit TFT screen which is 320x240. The Pi will be running a chrome browser in kiosk mode, and be set to automatically connect to an AQ+ server to deliver the application displayed.

Projects may wish to work directly with the browser for visualisations, or integrate with this project -the OpenDataKiosk which is an angular based application. The advantage of integrating with this app is that the responsive angular layout will collapse well into the PiTFT display, but also work on larger resolutions. See the page [[Bulding Plugins for OpenDataKiosk for details on the frameworks and operations to add a new plugin]]. We have already started work on an AirMap plugin for this framework. Attendees should feel free to copy/modify/extend this app.

