# init ban đầu

yum install wget -y

sudo wget https://yt-dl.org/downloads/latest/youtube-dl -O /usr/local/bin/youtube-dl

sudo chmod a+rx /usr/local/bin/youtube-dl

yum -y install epel-release

yum localinstall --nogpgcheck https://download1.rpmfusion.org/free/el/rpmfusion-free-release-7.noarch.rpm

yum -y install ffmpeg ffmpeg-devel



## download and merge

youtube-dl https://www.youtube.com/watch?v=AyuPegv-rz4 -f 'bestvideo+bestaudio'

nohup youtube-dl https://www.youtube.com/watch?v=ABT7I810oH8 -f 'bestvideo' -o video.mp4 &

nohup youtube-dl https://www.youtube.com/watch?v=ABT7I810oH8 -f 'bestaudio' -o video.m4a &

nohup youtube-dl https://www.youtube.com/watch?v=H4AN7yCM6BM -f 'bestvideo+bestaudio' &

nohup youtube-dl https://www.youtube.com/watch?v=TOnOtzsfxDY -f 'bestvideo+bestaudio' &

nohup ffmpeg -i video.mp4 -i audio.m4a -c copy output.mp4 &