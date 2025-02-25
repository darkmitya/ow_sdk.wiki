# Documentation

## `public class OpenWeatherSDK`

OpenWeatherSDK - A Java SDK for interacting with OpenWeather API. This class provides methods to fetch weather data for a given city.

## `public OpenWeatherSDK(String apiKey, UpdateMode mode, @Nullable String locale)`

Constructs a new OpenWeatherSDK instance with the specified API key, update mode, and locale.

 * **Parameters:**
   * `apiKey` — The API key to use for accessing the OpenWeather API. Cannot be empty or null.
   * `mode` — The update mode to use, either ON_DEMAND or POLLING.
   * `locale` — The locale to use for localized responses. If null, a default locale is used 'en'.
 * **Exceptions:** `IllegalArgumentException` — if the API key is empty or null.

## `public WeatherData getWeather(String cityName)`

Retrieves the weather data for the specified city. If the data is available in the cache, it is returned immediately. Otherwise, the method fetches the data from the OpenWeather API.

 * **Parameters:** `cityName` — The name of the city for which to retrieve weather data.
 * **Returns:** The weather data for the specified city.
 * **Exceptions:** `UnexpectedErrorException` — if there is an error while fetching the weather data.

## `public void cleanCashedCity()`

Clears the list of requested cached cities.