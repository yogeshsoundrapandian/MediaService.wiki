**Step 1. Add the JitPack repository to your build file**
<br>
allprojects {<br>
   repositories {<br>
      ...<br>
      maven { url 'https://jitpack.io' }<br>
   }<br>
}<br>
<br>
**Step 2. Add the dependency**<br>
<br>
dependencies {<br>
    implementation 'com.github.yogeshsoundrapandian:MediaService:v1.0.0’<br>
}<br>

***

class MediaService<br>
{<br>
class Audio{} //for audio<br>
class Video{} //for video<br>
class Image{} //for image<br>
}<br>
<br>
<b>_Class constructors_</b><br>
<br>
Audio(String FOLDERNAME)<br>
Video(String FOLDERNAME)<br>
Image(String FOLDERNAME)<br>
<br>
Audio, Video & Image class contains constructors which retrieves media based on folder name<br>
<br>

<b>_methods & return type_</b>

<b>_Audio :-_</b>

* getAudioList() -> returns all audio names in String ArrayList
* getAudioPath() -> returns all audio uri path in String ArrayList

<b>_Video :-_</b>

* getVideoList() -> returns all video names in String ArrayList
* getVideoPath() -> returns all video uri path in String ArrayList

<b>_Image :-_</b>

* getImageList() -> returns all image names in String ArrayList
* getImageBitmap() -> returns all image bitmap in Bitmap ArrayList
* getImagePath()-> returns all image URI path's in Uri ArrayList

<b>_Example -> How to retrive all audio lists_</b>

MediaService.Audio mAudio = new MediaService.Audior(*folder name*);

ArrayList() mAudioList = mAudio.getAudioList();
