[[ffmpeg]]

Chương trình thao tác với file [[mediaConvert]] ogg to mp3

<code>ffmpeg -i input.ogg output.mp3Trim mp3ffmpeg -ss 00:17:30 -to 00:23:35 -i input.mp3 2.mp3</code>

<code>ffmpeg -ss 00:14:44 -to 00:33:45 -i ../mp3/2021-09-26_063000.mp3 output.mp3</code>


Add image vào file mp4

: ffmpeg -hide_banner -loop 1 -i cover.jpg -i audio.mp3 -c:v libx264 -preset ultrafast -tune stillimage -c:a copy -pix_fmt yuv420p -shortest -vf scale=720:-2 out.mkv

: ffmpeg -hide_banner -loop 1 -i ../img/cover.png -i output.mp3 -c:v libx264 -preset ultrafast -tune stillimage -c:a copy -pix_fmt yuv420p -shortest -vf scale=720:-2 output.mp4

## Convert nhiều file cùng lúc

for i in *.ogg; do ffmpeg -i "$i" "${i%.*}.mp3"; done

Dùng lệnh for của command

## [[Lấy hình trong video]]

ffmpeg -i <input> -vf "select=eq(n\,34)" -vframes 1 out.pngffmpeg -i input.mp4 -r 2 outputFile_%02d.png

## Merge VideofileList.txt file './2021-09-22_063000.mp4'

ffmpeg -f concat -safe 0 -i fileList.txt -c copy mergedVideo.mp4## Gắn subtitle

ffmpeg -i 2021-09-27_103000.mp4 -vf subtitles=2021-09-27_103000.srt 2021-09-27_103000_subtitle.mp4

## Gắn vị trí

ffmpeg -hide_banner -loop 1 -i cover.jpg -i  t30.mp3 -c:v libx264 -preset ultrafast -tune  stillimage -c:a copy -pix_fmt yuv420p  -shortest -vf scale=720:-2 -vf  subtitles=sub.srt:force_style='MarginV=250'  output.mp4


ffmpeg --i file.mp4 subtitles=sub.srt:force_style='MarginV=250'  output.mp4



## Gắn Chuyển resolution 720

ffmpeg -i GH013879.MP4 -shortest -vf scale=720:-2 GH013879-out.MP4



## Speed up

ffmpeg -i GH013879.MP4 -filter:v "setpts=0.05*PTS" output.0.5.mp4



## Speed down

ffmpeg -i GH013879.MP4 -filter:v "setpts=2*PTS" output.0.5.mp4



## Xử lý file m3u

ffmpeg -protocol_whitelist https,file,tls,tcp,crypto -i 9.m3u -c copy output.mp4







// ======================================



# init ban đầu

yum install wget -y

sudo wget https://yt-dl.org/downloads/latest/youtube-dl -O /usr/local/bin/youtube-dl

sudo chmod a+rx /usr/local/bin/youtube-dl

yum -y install epel-release

yum localinstall --nogpgcheck https://download1.rpmfusion.org/free/el/rpmfusion-free-release-7.noarch.rpm

yum -y install ffmpeg ffmpeg-devel





# Cut Video by time

nohup ffmpeg -i output.mp4 -ss 00:00:22 -to 00:05:02 output/videobest_1.mp4 &

nohup ffmpeg -i output.mp4 -ss 00:05:35 -to 00:09:15 output/videobest_2.mp4 &

nohup ffmpeg -i output.mp4 -ss 00:16:44 -to 00:24:39 output/videobest_3.mp4 &

nohup ffmpeg -i output.mp4 -ss 00:25:07 -to 00:37:17 output/videobest_4.mp4 &

nohup ffmpeg -i output.mp4 -ss 00:42:25 -to 00:50:17 output/videobest_5.mp4 &

nohup ffmpeg -i output.mp4 -ss 01:11:58 -to 01:37:14 output/videobest_6.mp4 &

nohup ffmpeg -i output.mp4 -ss 01:38:53 -to 01:48:26 output/videobest_7.mp4 &

nohup ffmpeg -i output.mp4 -ss 02:07:54 -to 02:09:57 output/videobest_8.mp4 &

nohup ffmpeg -i output.mp4 -ss 02:12:37 -to 02:16:07 output/videobest_9.mp4 &

nohup ffmpeg -i output.mp4 -ss 02:16:15 -to 02:23:30 output/videobest_10.mp4 &









## download and merge



youtube-dl https://www.youtube.com/watch?v=AyuPegv-rz4 -f 'bestvideo+bestaudio'

nohup youtube-dl https://www.youtube.com/watch?v=ABT7I810oH8 -f 'bestvideo' -o video.mp4 &

nohup youtube-dl https://www.youtube.com/watch?v=ABT7I810oH8 -f 'bestaudio' -o video.m4a &

nohup youtube-dl https://www.youtube.com/watch?v=H4AN7yCM6BM -f 'bestvideo+bestaudio' &

nohup youtube-dl https://www.youtube.com/watch?v=TOnOtzsfxDY -f 'bestvideo+bestaudio' &





nohup ffmpeg -i video.mp4 -i audio.m4a -c copy output.mp4 &



// ======================================


