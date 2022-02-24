Lấy hình theo 1 khoảng thời gian trong video

`ffmpeg -i -vf "select=eq(n,34)" -vframes 1 out.pngffmpeg -i input.mp4 -r 2 outputFile_%02d.png`

