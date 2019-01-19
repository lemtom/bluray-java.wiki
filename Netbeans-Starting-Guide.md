In 2008, Chihiro Saito, a developer for Sun Microsystems, created a BD-J plugin for Netbeans. [You can download it here](http://plugins.netbeans.org/plugin/7949/bdprojecttype). 

With some minor tweaks, it can be used today. It takes care of a lot of stuff for you.

Some essential tools apparently got reorganized during the move from Java 7 to Java 8. You will need to have JDK7 or earlier somewhere on your computer. I have edited the [Ant build.xml to use VLC and take this into account](https://github.com/lemtom/bluray-java/blob/master/nb-plugin/build.xml).

You need to fill in the location of your JDK7 or earlier here:
```java
 <property name="OldJavaLocation" value=" "/>
```

In order for the free software VLC to be able to play Blu-Ray, you require libbluray. Please refer to VLC guides to find out more. In order for VLC to play your self-crafted Blu-Ray Java project, you need to have a video file running.

Paste the contents of [this directory](https://github.com/lemtom/bluray-java/tree/master/sample-video) in the ``/dist/DiscImage/BDMV/`` directory of your project.

Finally, replace the ``HelloTVXlet.java`` with [this file](https://github.com/lemtom/bluray-java/blob/master/nb-plugin/HelloTVXlet.java).

You should see this in VLC when you run the project:
[[/images/nbpscreen.png]] 