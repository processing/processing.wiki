# NB this all beta but it works
1. Install Manjaro ARM linux (Raspbian OS 64 bit is not ready)
2. Use pacman to update your system `sudo pacman -Syu`
3. Install aarch64 bit jdk `sudo pacman -S jdk-openjdk`
4. Install Sam Pottingers development version of [processing4](https://discourse.processing.org/t/processing-in-style-with-java-11/13776/5) 
5. Remove processing the version of java `rm -rf ~/linux/work/java` (it is wrong type)
6. Create a symbolic link from installed jdk

`ln -sfn /usr/lib/jvm/java-14-openjdk ~/linux/work/java`

You should now be good to go:-
![Processing on Manjaro ARM](https://aws1.discourse-cdn.com/standard10/uploads/processingfoundation1/original/2X/c/c72fcdfd3435b2819b8efb88f56f88461e3b4576.png)

