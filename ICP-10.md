# Mobile Programming-ICP10

***

# Task: Build an Earthquake app that includes programming elements like RESTful Services, ListView, Adapter, Recycling, Multi-Threading, and Async Task.

I have designed an android application using Kotlin which displays information about earthquakes. When we will click on the list item, the user is routed to the USGS website with the corresponding earthquake's information.

On the main activity, we display a seek bar to adjust the minimum magnitude. Results will display items with a magnitude equal to or greater than the minimum magnitude.
Seek bar is set to default 4 magnitude, min and max values can be updated in the below layout code snippet. 
```
<SeekBar
            android:id="@+id/slider"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:padding="@dimen/activity_horizontal_margin"
            android:max="6"
            android:min="1"
            android:progress="4"
            tools:ignore="UnusedAttribute" />

```
Seek bar has a seek bar change listener. Whenever the user slides the seek bar, the new value is updated in the displayable text view and a call is made to the API.

```
findViewById<SeekBar>(R.id.slider).setOnSeekBarChangeListener(object : SeekBar.OnSeekBarChangeListener {
            override fun onProgressChanged(p0: SeekBar?, p1: Int, p2: Boolean) {
                magText.text = p1.toString()
                initialMag = p1
            }

            override fun onStartTrackingTouch(p0: SeekBar?) {

            }

            override fun onStopTrackingTouch(p0: SeekBar?) {
                val task = EarthquakeAsyncTask()
                task.execute("$USGS_REQUEST_URL$initialMag")
            }
        })
```

Below are the screens of the main Activity of the application.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP10/EarthquakeApp/app/src/main/res/drawable/SS1.png)

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP10/EarthquakeApp/app/src/main/res/drawable/SS2.png)

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP10/EarthquakeApp/app/src/main/res/drawable/SS3.png)

HTTP URL connection is used to make the API calls and a buffered reader is used to read the response.
```
inputStream.bufferedReader().use {
                    val bufferdata = it.readText()
                
```
Updated the layout to add backgrounds and images to make it more user-friendly.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP10/EarthquakeApp/app/src/main/res/drawable/SS5.png)

I am using Kotlin's looping and casting syntax to extract data from the API response.
```
for (i in 0 until featuresArray.length() - 1) {
                        val mag = ((featuresArray.get(i) as JSONObject).get("properties") as JSONObject).getDouble("mag")
                        val place = ((featuresArray.get(i) as JSONObject).get("properties") as JSONObject).getString("place")
                        val time = ((featuresArray.get(i) as JSONObject).get("properties") as JSONObject).getLong("time")
                        val url: String = ((featuresArray.get(i) as JSONObject).get("properties") as JSONObject).getString("url")
                   }
                
```
I'm also using data classes in Kotlin to frame earthquake data objects.
```
data class Earthquake(
        /**
         * Magnitude of the earthquake
         */
        val magnitude: Double,
        /**
         * Location of the earthquake
         */
        val location: String,
        /**
         * Time of the earthquake
         */
        val timeInMilliseconds: Long,
        /**
         * Website URL of the earthquake
         */
        val url: String
)
```

When a user clicks on any list item, the user will be routed to the USGS website with the corresponding earthquake information.

```
val earthquakeUri = Uri.parse(currentEarthquake!!.url)

            val i = Intent(Intent.ACTION_VIEW)
            i.data = earthquakeUri
            startActivity(i)

```

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP10/EarthquakeApp/app/src/main/res/drawable/SS4.png)