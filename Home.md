Welcome to the Milon-HaReaya wiki!

# Tools used
- Twitter's Bootstrap - basic appearance.
- PhoneGap Build(PGB) - service that's compiles a .zip file to Android .apk format (based on PhoneGap[not build], A.K.A Cordova).  
Actually, it's possible to not use PhoneGap Build, and instead install local copy of Phonegap lib, and use it.  
Usually, PhoneGap/Cordova uses Android's Webkit (Browser-like library) to render the HTML/CSS/JS.  
However, it turns out that on some devices WebKit behaves differently, or buggy.  
Therefore, I've started using - 
- Crosswalk - a replacement for WebKit, based on Chromium. It makes sure that on all devices, no matter how old or how new, we'll get (almost) similar appearance and behaviour.

## Crosswalk's disadvantages:
- It increases the APK by ~20 MB
- It should create 2 .APKs - one for ARM and one for Intel CPUs.   
Both should be uploaded to Google Play, and every device will get only the relevant APK.  
However, the current plugin I've used for PGB creates only ARM CPU.  

Interesting question - what would happen when Intel device will download the app?  
Not clear - maybe it will just crush, maybe it will suggest to download a Crosswalk runtime for Intel.  

### Solution:
- Find an Intel device, and perform an experiment. Maybe it'll just download the runtime.
- If not, we can either:
    - Replace PGB's Crosswalk plugin with better Crosswalk solution (maybe develop a new plugin, maybe use PG instead of PGB)
    - Create a version without Crosswalk (like before), and upload it as Intel version APK for our tool, or as a different Google Play application

# Compiling APK
You have 4 options (that I think of):
- Create your own PGB account, and modify `build_phonegap.py` to support either accounts (based on info from `secret.py`)
- Use my PGB account (remind me to send you my `secret.py`)
    - Might be problematic - in the (rare..) case that we'll both send a compilation together - 1 of us might get the other's compilation result :(
    - If you want to go that path, please build a semaphore for `build_phonegap.py`
- Install local PhoneGap. 
    - Shouldn't be too hard.
    - Maybe it's even better, and will solve the Crosswalk ARM/Intel problem.
    - I didn't do this, because I want to create a product that the Rav will easily create new version of the application, without my help. Thus, it's better to keep less non-Python dependencies.
- Use another Cloud build service. It appears to be more services like PGB.
    
# Creating LaTeX
Currently, there are some local modifications for one LaTeX library in my computer, and another one that I've created for this project - based on my modifications.  

I just recently got notification that my changes have been accepted.  
Soon, I should check the new version, and package my library, and then (hopefully) I will update this section.

# Debugging
In order to debug, uncomment the `application android:debuggable="true"` line from `config.xml`.  
Compile APK.  
(Please note, that debuggable APKs are rejected by Google Play)  
Enable USB debugging from your phone.  
It's possible to use Chrome's Dev tools `Inspect Devices` feature to debug Android, but it's easier to download `GapDebug`. It can also install the APK on your phone with drag and drop :)
