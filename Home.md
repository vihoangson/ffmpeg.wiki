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

	```
	# convert to img
	ffmpeg -i <input> -vf "select=eq(n\,34)" -vframes 1 out.png 


	```
	# convert to img
	ffmpeg -i input.mp4 -r 1 output/outputFile_%02d.png

	!!! Lưu ý số -r càng nhỏ thì càng ít hình,
	-r: [[rate]] 

	``` ffmpeg -r 1 -i input.m2v -r 24 output.avi

## Merge VideofileList.txt file './2021-09-22_063000.mp4'

ffmpeg -f concat -safe 0 -i fileList.txt -c copy mergedVideo.mp4

## Gắn subtitle

	ffmpeg -i 2021-09-27_103000.mp4 -vf subtitles=2021-09-27_103000.srt 2021-09-27_103000_subtitle.mp4

## Gắn vị trí hình cover

	ffmpeg -hide_banner -loop 1 -i cover.jpg -i  t30.mp3 -c:v libx264 -preset ultrafast -tune  stillimage -c:a copy -pix_fmt yuv420p  -shortest -vf scale=720:-2 -vf  subtitles=sub.srt:force_style='MarginV=250'  output.mp4

	ffmpeg --i file.mp4 subtitles=sub.srt:force_style='MarginV=250'  output.mp4



## Gắn Chuyển resolution 720

Dùng để conver file từ video gopro

ffmpeg -i GH013879.MP4 -shortest -vf scale=720:-2 GH013879-out.MP4



## Speed up

!! Số càng nhỏ thì càng nhanh

ffmpeg -i GH013879.MP4 -filter:v "setpts=0.05*PTS" output.0.5.mp4



## Speed down

!! Số càng nhỏ thì càng nhanh

ffmpeg -i GH013879.MP4 -filter:v "setpts=2*PTS" output.0.5.mp4


## Xử lý file [[m3u]]

ffmpeg -protocol_whitelist https,file,tls,tcp,crypto -i 9.m3u -c copy output.mp4


// ======================================

## [[Cài đặt download youtube-db]]


# Cut Video by time chạy nền bằng nohup

nohup ffmpeg -i output.mp4 -ss 00:00:22 -to 00:05:02 output/videobest_1.mp4 &



