Welcome to the AlphaCenturiesA wiki!


1. Data come from the TrackBus server.
2. calculate how to get to the station.




https://www.youtube.com/watch?v=rVmxXpI28zU



I don't think Google offers a standlone traffic API as of now. However there are a couple options.

Render the Google Maps element in a WebView and use the Google JavaScript API to enable the traffic layer. The downside of this approach is that the UX likely wont be as nice as native programming. The upside is less coding.
http://code.google.com/apis/maps/documentation/javascript/

http://code.google.com/apis/maps/documentation/javascript/reference.html#TrafficLayer

Call another traffic provider's REST API and overlay on top of the native iOS map component. This overlay is pretty straightforward through code if you get a KML response. The two I know of are MapQuest (yes, they are still around!) and Yahoo (though their API is in transition now).
http://www.mapquestapi.com/traffic/

http://developer.yahoo.com/traffic/rest/V1/index.html