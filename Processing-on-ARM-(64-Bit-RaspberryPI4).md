## NB this all beta but it works
1. Install [Manjaro ARM linux](https://forum.manjaro.org/t/manjaro-arm-20-04-released/133374) (Raspbian OS 64 bit is not ready)
2. Use pacman to update your system `sudo pacman -Syu`
3. Install aarch64 bit jdk `sudo pacman -S jdk-openjdk`
4. Install Sam Pottingers development version of [processing4](https://discourse.processing.org/t/processing-in-style-with-java-11/13776/5) 
5. Remove processing the version of java `rm -rf ~/linux/work/java` (it is wrong type)
6. Create a symbolic link from installed jdk

`ln -sfn /usr/lib/jvm/java-15-openjdk ~/linux/work/java`

You should now be good to go:-
![Processing on Manjaro ARM](https://aws1.discourse-cdn.com/standard10/uploads/processingfoundation1/original/2X/c/c72fcdfd3435b2819b8efb88f56f88461e3b4576.png)

## Video library
You should manually install the latest beta version of the [video library](https://github.com/processing/processing-video/releases/tag/). There are some missing gstreamer plugins that need to be installed on Manjaro (but I did it automatically, so I can't remember what I did). You also need to modify code

![video capture test](https://aws1.discourse-cdn.com/standard10/uploads/processingfoundation1/optimized/2X/9/9e9941b5583c2d9d9bebad95eab382d468979604_2_999x750.png) 

see 
[processing forum](https://discourse.processing.org/t/video-capture-on-raspberrypi4-with-manjaro-arm/21523).

For some reason the official alpha processing-4.03a prevents the sketches from running see my [blog entry][blog], so you should avoid that.

[blog]:https://monkstone.github.io/jruby_art/update/2021/01/21/ManjaroArm.html
