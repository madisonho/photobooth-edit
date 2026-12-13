<div align="center">

# Self-Editing Photobooth

A browser photo booth that films you while it takes your photos, edits the video for you, and prints a strip, styled after a 1920s automaton booth.

[![MIT](https://img.shields.io/badge/license-MIT-191919?style=flat-square)](LICENSE)
[![html: no build step](https://img.shields.io/badge/html-no%20build%20step-191919?style=flat-square)](index.html)
[![Live site](https://img.shields.io/badge/live-photobooth--edit.vercel.app-191919?style=flat-square&logo=vercel&logoColor=white)](https://photobooth-edit.vercel.app)

**Made by [@madsinmaking](https://www.instagram.com/madsinmaking/) on Instagram →**

<a href="https://www.instagram.com/madsinmaking/"><img src="docs/instagram.svg" height="28" alt="Instagram @madsinmaking"></a>

### [▶ Try it live](https://photobooth-edit.vercel.app)

<a href="https://photobooth-edit.vercel.app"><img src="docs/screenshot.jpg" width="720" alt="Self-Editing Photobooth"></a>

</div>

## What it does

- Records a vertical 9:16 video of you while it takes 4 or 8 photos (pick under the shutter button).
- The camera screen shows the same wider framing as the photos, so you can see everything that will be in the strip.
- A 3-2-1 countdown before each photo shows on screen only, never in the video.
- Each photo gets a flash and a shutter click, then pops up in black and white on the video.
- Pick **Normal** or **Flicker** under the shutter button. Flicker strobes each photo on and off: six fast blinks, then six slower pulses, then a cut before the next pose.
- At the end, a 2" × 6" photo strip prints out. With 8 photos you get a 4" × 6" sheet: two strips side by side.
- Type a **caption** on the print screen and it's stamped along the bottom of the strip. It's typed in a typewriter font on one line, and the field stops accepting text once the line is full (a thin bar under the field shows how full it is). Leave it blank and the strip gets today's date, like the old booths' date stamp.
- Switch the printed photos between **B&W** and **Color** on the print screen. Color is exactly what the camera saw, with no filter or effects. The pop-ups in the video stay black and white.
- **Save Video** downloads the video (MP4 in Chrome and Safari). **Print Photo** downloads the photo strip: a US Letter page at 300 DPI with dotted cut lines that prints at real booth-strip size at 100% / "Actual size".

## Run your own copy

1. **Get the code.** Clone it:

   ```bash
   git clone https://github.com/madisonho/photobooth-edit.git
   cd photobooth-edit
   ```

   Or click the green **Code** button above, choose **Download ZIP**, and unzip it.

2. **Start a local server.** The camera only works on `localhost` or HTTPS, so opening the file directly won't work. From the project folder, run:

   ```bash
   python3 -m http.server 8642
   ```

   (Python 3 comes with macOS. On Windows, use `py -m http.server 8642`.)

3. **Open it.** Go to http://localhost:8642 in Chrome or Safari and allow camera access. Add `?test` to the URL to use a cartoon stand-in camera while you're working on it.

4. **Put it online (optional).** Import the repo on [Vercel](https://vercel.com/new) or any static host. There's no build step, so the default settings work.

## Files

- `index.html`: the whole app (no build step)

## Credits

- Fonts from [Google Fonts](https://fonts.google.com) (IM Fell English, Josefin Sans, Special Elite), under the SIL Open Font License.

## License

[MIT](LICENSE). Made by [@madsinmaking](https://www.instagram.com/madsinmaking/). If you post something made with this, please tag so that I can see!
