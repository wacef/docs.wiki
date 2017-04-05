# SnowBoy

You can now register your Hotword **directly from Sofia**.

It is done automatically at the keyword setting if the speech recognition engine chosen for the hotword is Snowboy.


![](https://image.ibb.co/jJAyRF/Screenshot_from_2017_04_05_11_37_39.png)

```diff
+ You can also use keyword templates saved by other users, that is if they have a sufficient number of samples.
+ Only the keyword `snowboy` provided with the Sofia installation is universal and can be used without
+ recording your voice beforehand.
```

The Snowboy hotword detection engine allows you to record a magic word to recognize via your own voice.
Here is the procedure to follow:

1. Go to [Snowboy website](https://snowboy.kitt.ai/)
2. Click on **Log in**

   * You can subscribe with your **Github, Google or Facebook** account

3. Click on **Create Hot Word**

   * Hotword Name: the trigger word you want to record (low case)
   * Language: your language, it is handy for the accent.

4. Click on **Record my voice**
5. Click on **Record** for the 3 records ( your navigator may ask your for permission to use your mic, click on **Accept** )
6. Click on **Test the model**
7. Fill the pieces of information of sex and age for your voice
8. Click on **Run the test**
9. Say the word with a high-level voice, it should recognize the word and indicate **Test successful**
10. Click on **Save and download**

    * You should get a file `<your_hotword>.pmdl` (make sure that it is all written in low case )

11. Place then the file `<your_hotword>.pmdl` in ` stt_engines/snowboy/resources/ `  
12. Close Sofia and run it again and make sure that:

    *   `snowboy` is selected in  `Settings / Voice recognition / Recognition of magic word`
    * `<your_hotword>` is selected in `General / Magic word`
