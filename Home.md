**Step 1. Add the JitPack repository to your build file**

allprojects {
   repositories {
      ...
      maven { url 'https://jitpack.io' }
   }
}

**Step 2. Add the dependency**

dependencies {
    implementation 'com.github.yogeshsoundrapandian:MediaService:v1.0.0’
}

***

class MediaService
{
class AudioExtractor{} //for audio
class VideoExtractor{} //for video
class ImageExtractor{} //for image
}

<b>_Class constructors_</b>

AudioExtractor(Context , String , String)
VideoExtractor(Context , String , String)
ImageExtractor(Context , String , String)

Audio, Video & Image class contains constructors which retrieves media based on arguments

* arg 1 -> Context -> pass activity context (eg: MainActivity.this)
* arg 2 -> folder name -> if you want to retrieve media from specific folder -> pass folder name as string else null
* arg 3 -> sort type -> if you want to retrieve & sort media -> pass below strings
<br>"DURATION" -> sorts audio, video list based on duration
<br>"DATE" -> sorts audio, video, image list based on date taken
<br>"SIZE" -> only for image, sorts image list based on image size.

<b>_methods & return type_</b>

<b>_AudioExtractor :-_</b>

* getAudioNameList() -> returns all audio names in String ArrayList
* getAudioIdList() -> returns all audio index in Long ArrayList
* getAudioUriList() -> returns all audio URI path's in Uri ArrayList

<b>_VideoExtractor :-_</b>

* getVideoNameList() -> returns all video names in String ArrayList
* getVideoIdList() -> returns all video index in Long ArrayList
* getVideoUriList() -> returns all video URI path's in Uri ArrayList

<b>_ImageExtractor :-_</b>

* getImageNameList() -> returns all image names in String ArrayList
* getImageIdList() -> returns all image index in Long ArrayList
* getImageUriList() -> returns all image URI path's in Uri ArrayList

<b>_Example -> How to retrive all audio lists_</b>

MediaService.AudioExtractor mAudio = new MediaService.AudioExtractor(this, null, null);

ArrayList() mAudioList = mAudio.getAudioNameList();
