# Weather

The widget and seven-day forecast use [Open-Meteo](https://open-meteo.com/en/docs) at
`https://api.open-meteo.com` without a connection. Both use the workspace's `temperature_unit`
and fall back to a person's company address when the person has no address.

## Widget compatibility

Keep the `WeatherTextWidget` wrapper until the app's version of the `attio/widget-text-children`
lint rule accepts a decoration beside text children directly.
