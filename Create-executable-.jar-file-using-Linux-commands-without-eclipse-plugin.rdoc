Here are the list of commands you need to execute in order to create executable .jar files.

root@localhost:~# pwd
/root
 
root@localhost:~# mkdir crunchify
 
root@localhost:~# cd crunchify/
 
root@localhost:~/crunchify# mkdir src
 
root@localhost:~/crunchify# mkdir src/package
 
root@localhost:~/crunchify# cd src/package/
 
root@localhost:~/crunchify/src/package# vi Crunchify.java
 
root@localhost:~/crunchify/src/package# cat Crunchify.java 
public class Crunchify 
{ 
    public static void main(String args[]) 
    { 
        System.out.println("\n\nHello there... /n This is an example to create executable .jar file using only commands...\n\n"); 
    } 
} 
 
root@localhost:~/crunchify/src/package# cd ..
 
root@localhost:~/crunchify/src# mkdir build
 
root@localhost:~/crunchify/src# mkdir build/classes
 
root@localhost:~/crunchify/src# javac -sourcepath src -d build/classes package/Crunchify.java
 
root@localhost:~/crunchify/src# cd package/
 
root@localhost:~/crunchify/src/package# cp Crunchify.java ../
 
root@localhost:~/crunchify/src/package# cd ..
 
root@localhost:~/crunchify/src# java -classpath build/classes/ Crunchify
 
 
Hello there... /n This is an example to create executable .jar file using only commands...
 
 
root@localhost:~/crunchify/src# echo Main-Class: Crunchify>myManifest
root@localhost:~/crunchify/src# jar cfm build/Crunchify.jar myManifest -C build/classes/ .
root@localhost:~/crunchify/src# java -jar build/Crunchify.jar
 
 
Hello there... /n This is an example to create executable .jar file using only commands...
 
 
root@localhost:~/crunchify/src# 
 
root@localhost:~/crunchify/src# cd build/
 
root@localhost:~/crunchify/src/build# ls -ltra
total 16
drwxr-xr-x 2 root root 4096 Mar 31 00:48 classes
drwxr-xr-x 4 root root 4096 Mar 31 00:52 ..
-rw-r--r-- 1 root root  830 Mar 31 00:52 Crunchify.jar
drwxr-xr-x 3 root root 4096 Mar 31 00:52 .
And you are all set.

As you see above, you have Crunchify.jar file created under /root/crunchify/src/build folder.