# Mobile Programming-ICP11

***

# Task: Accessing the hardware components of the Android system

I have designed an android application using Kotlin to access the Android system's hardware components like Maps, Camera, Audio, and Storage.

On the MainActivity of the application, we display 4 buttons one for each hardware function as shown below.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP11/AndroidHardware/app/src/main/res/drawable/ss1.png)

When we click on LOCATE ME, the user will be asked permission for accessing the Location.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP11/AndroidHardware/app/src/main/res/drawable/ss2.png)

```
ActivityCompat.requestPermissions(this,
                    arrayOf(Manifest.permission.ACCESS_COARSE_LOCATION), LOCATION_PERMISSION_RESULT_CODE)
            
```

Once the user grants permission, the current location of the user will be marked on the map.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP11/AndroidHardware/app/src/main/res/drawable/ss3.png)

```
 val locationManager:LocationManager=(this.getSystemService(Context.LOCATION_SERVICE) as LocationManager)
               val location = locationManager.getLastKnownLocation(LocationManager.NETWORK_PROVIDER)
               latitude=location.latitude
               longitude=location.longitude
               userCurrentLocationCorodinates= LatLng(latitude,longitude)

```

When we click on TAKE PHOTO, the user will be asked permission for accessing the Camera.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP11/AndroidHardware/app/src/main/res/drawable/ss4.png)

TAKE PHOTO button will open the camera to capture the picture. The picture will be displayed as shown below.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP11/AndroidHardware/app/src/main/res/drawable/ss5.png)

```
 val cameraIntent = Intent(MediaStore.ACTION_IMAGE_CAPTURE)
        if (cameraIntent.resolveActivity(packageManager) != null) {
            startActivityForResult(cameraIntent, TAKE_PHOTO_CODE)
        }
```

When we click on RECORD, the user will be asked permission for accessing the microphone. Once permission is granted, the user can start recording the audio.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP11/AndroidHardware/app/src/main/res/drawable/ss6.png)

```
    private fun startRecording() {
        mRecorder = MediaRecorder()
        mRecorder!!.setAudioSource(MediaRecorder.AudioSource.MIC)
        mRecorder!!.setOutputFormat(MediaRecorder.OutputFormat.THREE_GPP)
        mRecorder!!.setAudioEncoder(MediaRecorder.AudioEncoder.AMR_NB)
        mRecorder!!.setOutputFile(mFileName)
        mRecorder!!.prepare()
        mRecorder!!.start()
}
```

When we click on STORAGE, the user will be routed to the Storage page where the user can enter text and click on SAVE. The entered text will be stored in Internal storage.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP11/AndroidHardware/app/src/main/res/drawable/ss7.png)

```
val textFile=File(file,FILENAME)
            val writer=FileWriter(textFile)
            writer.append(text.plus(" ").plus(txt_content!!.text.toString()))
            writer.flush()
            writer.close()
            Toast.makeText(this,"Saved successfully",Toast.LENGTH_LONG).show()
```

When we click on OPEN, the text entered will be displayed at the bottom.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP11/AndroidHardware/app/src/main/res/drawable/ss8.png)

```
  val path= "${this.filesDir}/Maneesha/$FILENAME"
        val file = File(path)
        if(file.exists()){
            val text : String = file.bufferedReader().use {
                it.readText()
            }
            txt_content!!.setText("")
            contenttoDisplay!!.setText(text)
        }
       
```

If the user wishes to add some more text to the file, It will be appended as shown below.

![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP11/AndroidHardware/app/src/main/res/drawable/ss9.png)

```
            writer.append(text.plus(" ").plus(txt_content!!.text.toString()))
```



