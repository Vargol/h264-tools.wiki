Welcome to the h264-tools wiki!

This is a 'port' of carat/h64-tools to MacOS. Not a lot of porting needed just a header needed removing.

Using these tools to Convert 3D blu-ray 'rips' to SDS 3D mkv files for watching in VR head sets.

These are example steps, doing this way requires ~ 0.5TB of disk space.
There's a script on the wiki to do this using named pipes so that you only need the
disk space, it also uses ffprobe to set some values hard coded in this example.


Rip your legally owned 3D blu-rays using MakeMKV, make sure you copy the 3D stream.

Use ffmpeg to extract to a raw h264 stream.

`ffmpeg -y -i my3dblu.mkv -f h264 -c:v copy -bsf:v h264_mp4toannexb demuxed.h264`


use ldecod to extract the left eye and right eye views
                    
`ldecod -p DecodeAllLayers=1 -p InputFile=demuxed.h264 -p OutputFile=dec.yuv -p Silent=1`

This will create two very large files called dec_ViewId0000.yuv dec_ViewId0001.yuv (approx 60G per hour of movie run time each).  Use to merge them into one very large file.

`yuvsbspipe -w 1920 -h 1080 -n 48 -l dec_ViewId0000.yuv -r dec_ViewId0001.yuv -sbs -o sbs.yuv &`

Finally use ffmpeg to convert to mp4, muxing in the audio from the original file converted to ac3. 

`ffmpeg -y -f rawvideo -pixel_format yuv420p -video_size 3840x1080 -framerate 23.976 -i sbs.yuv -i $INPUT -c:v libx265 -crf 25 -map 0:v:0  -c:a aac -map 1:a -map 1:s -c:s copy my_3d_movie.mkv`


