This repository contains part of the code for ACM at CSUF's [Blinking Lights](https://blink.acmcsuf.com) event! The intention of the event is to encourage creativity without necessarily being good at programming. The event is meant to be a few hours long, so it's more like a short Hackathon.

In this event, people will be writing small Python/JavaScript programs that control the LED lights on a Christmas tree. The positions of these LEDs are scanned before the event begins by recording a video of the tree and processing it (see [Scanning the Tree](#scanning-the-tree)).

# Repositories

- `christmas` contains code to scan the tree and process LEDs and images. It also contains wiki pages for the whole project. You are here.
- [`christmasd`](https://github.com/acmCSUFDev/christmasd) contains server implementations to allow people to connect to the tree.
  - `christmasd` itself refers to the server that runs on the Raspberry Pi (see [Hardware](#hardware)).
  - `christmasd-test` is specifically for testing. It gives each user a webpage that simulates the tree LEDs in real-time using the same exact protocol for testing.
- [`christmas-client-js`](https://github.com/acmCSUFDev/christmas-client-js) contains a JavaScript library to interact with `christmasd`.
- [`christmas-client-py`](https://github.com/acmCSUFDev/christmas-client-py) contains a Python library to interact with `christmasd`.
- [`christmas-js-example`](https://github.com/acmCSUFDev/christmas-js-example) contains an example of using `christmas-client-js`.
- [`christmas-py-example`](https://github.com/acmCSUFDev/christmas-py-example) contains an example of using `christmas-client-py`.

# Hardware

The following hardware is needed for this event:

- [Christmas Tree](https://www.amazon.com/Best-Choice-Products-Artificial-Christmas/dp/B018FDYGVM)
    - Price: $49.99
    - Size: 6ft (~1.8m)
- Raspberry Pi
    - Any Pi will do, but for this event, we're using a Raspberry Pi Zero.
- 4 of [LED Strips (12V)](https://www.amazon.com/ALITOVE-LED-Individually-Addressable-Waterproof/dp/B01AG923EU)
    - Actual LED bulbs rather than strips, so better for 2D use.
    - 0.3W per bulb, 50 bulbs per strip, 15W per strip
        - For 5V, 3A per strip
        - For 12V, 1.25A per strip
    - Price:
        - $18.50 (50x, 13ft, 4m)
        - $37.00 (100x, 26ft, 8m)
        - $55.50 (150x, 39ft, 12m)
- [LED Power Supply (12V)](https://www.amazon.com/ALITOVE-Adapter-Converter-100-240V-5-5x2-1mm/dp/B01GEA8PQA)
    - Price: $11.99
    - 12V 5A, so can power 4 strips or 200 bulbs

The 4 LEDs' data line can safely be chained together and plugged into the Raspberry Pi with any GPIO pin that works.

# Scanning the Tree

This section outlines how to scan the Christmas tree for the `led-points.csv` file which lists the physical coordinates of the LED bulbs on a 2D plane. The code for this will be in the `christmas` repo.

## Requirements

- Any video camera. I used my Pixel 6a recording at 60fps.
- The setup with the `worm` program loaded in. Prefer 200ms for the delay.

## Steps

### Recording the video

Record the video of the ACM tree while the `worm` program is running.

It is recommended that you record with a stabilizer or tripod. If you don't
have one, you can use a stack of books or something. The less shaky the video,
the better the results will be.

It is also recommended that you record at 60fps. This will give you more frames
to work with and more lee-way when you're trying to find the timestamp of the
first LED turning on.

If you use Android, it is recommended that you use the [Open
Camera][open-camera] app. It has a lot of useful features, including the
ability to tune down the ISO and exposure time, which will reduce the amount of
noise in the video.

[open-camera]: https://opencamera.org.uk/

### Finding the timestamp

Find the timestamp of the frame where the first LED turns on.

You might want to use <kbd>,</kbd> and <kbd>.</kbd> to go frame by frame. Some
video players like `mpv` support this.

It's OK if you're off by a few frames. You can always run the process again.

### Extracting the frames

Run `extract-frames`.

Examples:

```sh
extract-frames --start-time 1.9 path/to/video.mp4
extract-frames --start-time 1:25 path/to/video.mp4 path/to/frames/output
```

Keep `--num-leds` and `--worm-speed` the same as the `worm` program.

### Resizing the frames

Run `ffmpeg-bulk` to resize the images to a reasonable size, e.g. 512px.

Examples:

```sh
ffmpeg-bulk.sh -y -vf scale=512:512:force_original_aspect_ratio=decrease \
    path/to/frames/output \
    path/to/frames/output-small/?.jpg
```

This step is optional, but it will make using the data points much easier.

### Threshold-masking the frames

Run `ffmpeg-bulk` again with `ffutil` to apply a threshold mask to the images.

Examples:

```sh
ffmpeg-bulk.sh -y $(ffutil threshold 288x512 0.8) \
    path/to/frames/output-small \
    path/to/frames/output-threshold/?.jpg
```

If any of the LEDs are not visible in the thresholded images, the next step
will fail. You can try adjusting the threshold value (`0.8` in the example
above).

### Finding the LED positions

Run `big-spot` to find the positions of the LEDs in the thresholded images.
The output will be in a `led-points.csv` file containing `(x, y, area)`.

Examples:

```sh
big-spot -o path/to/frames/output-threshold/data path/to/frames/output-threshold
```

If any of the coordinates are off, you can try running `big-spot` again with
the `--output-png` flag, which will output all chosen spots for each frame in
a PNG file. You can then open the PNG file and see if the spots are correct.

The PNG files are not required for the next step. Only the `led-points.csv`
file is required.