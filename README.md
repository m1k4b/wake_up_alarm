# Wake Up Alarm
Wake Up is an alarm clock that I first made for myself, but I released it because it's fun.

*The project isn't still finished, some features are just not working*


# Features
- **Custom alarms**
  You can choose between 3 different types of alarms :
  
   - Songs : You can choose any song that is on the platforms (using DeezerAPI and a Youtube Downloader)
   - Basic alarms : There are actually two basic alarms : a stupid one, and a very classic one
   - Custom audio files (**NOT FINISHED**) : You can manually put a file in the custom alarms folder, *but I am gonna make an interface for it*

- **Local Webapp**
  You can set up your alarms in the webapp

# How to install Wake Up Alarm
First you need to run the following command :

```python -m pip install -r requirements.txt```

*Note*: Replace "python" by "python3" if you are on Linux 

Then, start the server :
```python app.py```
*or*
```flask run```

And, finally, open in your browser [the server adress](http://localhost:8080/)

# Limitations
**You have to host the website** *yourself* **and have a device that is on all the night (this device will actually ring the alarm)**

**I developped this project on Windows and I haven't tried on MacOS or Linux. It might work on Linux, but probably not on MacOS.**
