-----------
## Class Camera
> Camera class

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Camera(width=224, height=224, cap_mode=0)` : Camera object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`width` : camera width. default 224  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`height` : camera height. default 224  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cap_mode` : default 0  
<br/>

* **Variables**
   
&nbsp;&nbsp;&nbsp;&nbsp;`value` : Return real-time camera image    
<br/>

* **Methods**
   
&nbsp;&nbsp;&nbsp;&nbsp;`show()` : display camera image  
<br/>

* **Example**
~~~python
from pop import Camera
import cv2
cam = Camera(300,300)
cv2.imshow('cam_img',cam.value)
~~~

-----------
## Class IPyCamera
> Camera class used in Jupyter-Lab

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`IPyCamera(width=224, height=224, cap_mode=0, auto_load=True)` : IPyCamera object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`width` : camera width. default 224  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`height` : camera height. default 224  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cap_mode` : default 0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`auto_load` : True
<br/><br/>


* **Variables**

&nbsp;&nbsp;&nbsp;&nbsp;`value` : Return real-time camera image  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`show()` : display camera image  
&nbsp;&nbsp;&nbsp;&nbsp;`stop()` : stop display camera image  
<br/>

* **Example**
~~~python
# in Jupyter-lab
from pop import IPyCamera
cam = IPyCamera(300,300)
cam.show()
~~~

-----------
## Class Audio
> Audio

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Audio(blocking=True, cont=False)` : Audio object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`blocking` : If True, working in blocking mode. Else non-blocking mode. Default is False.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cont` : If True, repeat playing file. Else play one time. This is working in only non-blocking mode. Default is False.
<br/>

* **Methods**
   
&nbsp;&nbsp;&nbsp;&nbsp;`stop()` : Stop playing if in non-blocking mode. This method is used in subclass like 'AudioPlay'.   
&nbsp;&nbsp;&nbsp;&nbsp;`close()` : Clear audio resources explicitly. This method is used in subclass like 'AudioPlay'.  
<br/>

* **Example**
~~~python
from pop import Audio

~~~

-----------
## Class AudioPlay
> AudioPlay. Inherited Audio class.

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`AudioPlay(file, blocking=True, cont=False)` : AudioPlay object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`file` : Name of WAV file to play.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`blocking` : If True, working in blocking mode. Else non-blocking mode. Default is True.<br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cont` : If True, repeat playing file. Else play one time. This is working in only non-blocking mode. Default is False.
<br/>

* **Methods**
   
&nbsp;&nbsp;&nbsp;&nbsp;`run()` : Start playing the file.   
&nbsp;&nbsp;&nbsp;&nbsp;`isPlay()` :  Return playing status. True means playing now, False means stopped.  
<br/>

* **Example**
~~~python
from pop import AudioPlay
import time 

with AudioPlay("/usr/share/sounds/alsa/Side_Left.wav", False, True) as play:   
    play.run()
    print("Start Play...")
    for _ in range(12):  
        time.sleep(1)

    play.stop()
    print("Stop play...")
~~~

-----------
## Class AudioPlayList
> AudioPlayList. Inherited Audio class.

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`AudioPlayList(files, blocking=True, cont=False)` : AudioPlayList object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`files` : Names of WAV file to play. (list type)   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`blocking` : If True, working in blocking mode. Else non-blocking mode. Default is True.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cont` : If True, repeat playing file. Else play one time. This is working in only non-blocking mode. Default is False.
<br/>

* **Methods**
   
&nbsp;&nbsp;&nbsp;&nbsp;`isPlay()` : Return playing status. True means playing now, False means stopped.  
&nbsp;&nbsp;&nbsp;&nbsp;`run(pos=0)` : Start playing the file.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`pos` : Index of WAV file in playing list. Default is 0.  
<br/>

* **Example**
~~~python
from pop import AudioPlayList
import time 

playlist = ["/usr/share/sounds/alsa/Front_Center.wav", "/usr/share/sounds/alsa/Side_Left.wav", "/usr/share/sounds/alsa/Side_Right.wav"]

with AudioPlayList(playlist) as play:
    print("Start PlayList...") 
    play.run()
~~~

-----------
## Class AudioRecord
> AudioRecord. Inherited Audio class.

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`AudioRecord(file, sFormat=8, sChannel=1, sRate=48000, sFramePerBuffer=1024)` : AudioRecord object. Only non-blocking mode is supported.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`file` : Name of WAV file to save.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sFormat` : Sampling type. 8 is paInt16, 2 is paInt32, 1 is pa Float32. Default is 8. (int type)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sChannel` : Number of channel. Default is 1.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sRate` : Sampling rate(Hz). Default is 48000.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sFramePerBuffer` : Frame per buffer. Default 1024.  
<br/>

* **Methods**
   
&nbsp;&nbsp;&nbsp;&nbsp;`run()` : Start recording.   
<br/>

* **Example**
~~~python
from pop import AudioRecord
import time 

with AudioRecord("my_record.wav") as record:
    record.run()
    print("Start Recording...") 

    for _ in range(5):
        time.sleep(1)

    record.stop()
    print("Stop Recording...") 
~~~

-----------
## Class Tone
> Tone. 

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Tone(tempo=100, volume=.5, rate=48000, channels=1)` : Tone object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`tempo` : Tempo of melody. Default is 100.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`volume` : Volume of meldy. Default is 0.5. (0 ~ 1)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`rate` : Sampling rate(Hz). Default is 48000.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`channels` : Number of channels. Default is 1.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`close()` : Clear audio resources explicitly.  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;`setTempo(tempo)` : Set the tempo of melody.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`tempo` : Value of tempo.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`rest(duration)` : Intervals of silence.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`duration` : Duration of silence. (4, 2, 1, 1/2, 1/4, ...)   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`play(octave, pitch, duration)` : Play the melody.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`octave` : Octave of melody. (1 ~ 8)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`pitch` : Pitch of melody. ("DO", "DO#", "RE", "RE#", "MI", "FA", "SOL", "SOL#", "RA", "RA#", "SI")  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`duration` : Duration of melody.  
<br/>

* **Example**
~~~python
from pop import Tone
import time 

with Tone() as tone:
    for n in [1, 3, 5, 7, 8, 10, 12]:
        tone.play(3, n, 4)
~~~

-----------
## Class SoundMeter
> SoundMeter. 

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`SoundMeter(sampleFormat=pyaudio.paInt16, channelNums=1, framesPerBuffer=1024, sampleRate=48000)` : SoundMeter object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sampleFormat` : Sampling type. Default is pyaudio.paInt16.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`channelNums` : Number of channel. Default is 1.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`framesPerBuffer` : Frame per buffer. Default 1024.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sampleRate` : Sampling rate(Hz). Default is 48000.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`stop()` : Stop measurement and clear audio resources explicitly. <br/>
&nbsp;&nbsp;&nbsp;&nbsp;`setCallback(func, *args)` : Set user callback method and start measurement.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`func` : User callback method.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`*args` : Argument to be conveyed to user callback method. (skippable)  
<br/>

* **Example**
~~~python
from pop import Tone
import time 

sm = SoundMeter()

def onSoundMeter(rms, inData):
    if(rms>600):
        print(rms)

sm.setCallback(onSoundMeter)

input("input something")

sm.stop()
~~~