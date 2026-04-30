# Installing Logstash on Windows

A video-based tutorial on how to install Logstash on Windows is coming soon! Until then, you can find the written instructions below.

1. Make sure you have Java 8 installed. If not, you can download it here. You can proceed and attempt to start up Logstash and you will find out if Java is installed.
2. Go to the download page and download Logstash (you should download the zip file, and make sure you download version 6.x)
3. Unzip the zip archive
4. Open up the Command Prompt (start menu > search > "cmd")
5. Navigate to the extracted archive (e.g. cd C:\path\to\logstash )
6. Run the following command: bin\logstash -e "input { stdin { } } output { stdout { } }"

Logstash should now start up correctly.
