# Mobile Programming-ICP13

***

# Task:  Working with Speech to Text application

***
In this ICP I have gained hands-on experience with the speech-to-text feature in android.

I have used SharedResources to retrieve the name from the User's speech and edit it using the shared resource editor. Assigned a custom name for the XML file.

```
        preferences=getSharedPreferences("Maneesha", Context.MODE_PRIVATE);
```
Substrings were used to retrieve the name alone instead of the sentence. I have handled 2 use cases for this ICP, which can be elaborated on in real-time. 

```
if(result.get(0).contains("name")){
                            String name;
                            String nameis="my name is ";
                            if (result.get(0).contains(nameis)){
                                Integer length = nameis.length();
                                name = result.get(0).substring(length);

                            }
                            else {
                                name = result.get(0).substring(result.get(0).lastIndexOf(' ') + 1);
                            }
                            editor.putString("name", name).apply();
                            tts.speak("Hello, "+name,
                                    TextToSpeech.QUEUE_FLUSH, null);
                            mVoiceInputTv.append(Html.fromHtml("<p style=\"color:grey;\">Speaker : Hello, "+name+"</p>"));
                        }
```

Keywords from the user's speech will be parsed to give an appropriate response.

```
if(result.get(0).contains("not feeling well")){
                            tts.speak("I can understand. Please tell me your symptoms in short",
                                    TextToSpeech.QUEUE_FLUSH, null);
                            mVoiceInputTv.append(Html.fromHtml("<p style=\"color:grey;\">Speaker : I can understand. Please tell your symptoms in short</p>"));
                        }
```


![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP13/SpeechToText/app/src/main/res/drawable/ss1.png)


![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP13/SpeechToText/app/src/main/res/drawable/ss2.png)


![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP13/SpeechToText/app/src/main/res/drawable/ss3.png)


![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP13/SpeechToText/app/src/main/res/drawable/ss4.png)


![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP13/SpeechToText/app/src/main/res/drawable/ss5.png)


![](https://github.com/ManeeshaKondisetty/MobileProgramming/blob/main/ICP13/SpeechToText/app/src/main/res/drawable/ss6.png)




