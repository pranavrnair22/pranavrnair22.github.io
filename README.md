# Pranav Rajesh Nair – Robotics Portfolio

Live at: https://pranavrnair22.github.io

## Put the site online (once)
1. On GitHub, create a new **public** repository named exactly `pranavrnair22.github.io`.
2. Click **Add file → Upload files** and drag in everything in this folder
   (`index.html`, `README.md`, and the `assets` folder).
3. Click **Commit changes**, wait 1–2 minutes, then open https://pranavrnair22.github.io

## Add your videos
Each project has a media slot in `index.html` that looks like this:

    <div class="media" data-youtube="" data-clip="assets/video/rbc.mp4" data-caption="..."></div>

You can fill it in two ways:

**Short looping clip (5–15 s, silent, under ~10 MB):** save the file with the
matching name in `assets/video/` and upload it. The clip names are:

| Project | File name |
| --- | --- |
| Odometry in snow and rain | `assets/video/boreas.mp4` |
| Ranked Behavior Cloning | `assets/video/rbc.mp4` |
| Safety layer | `assets/video/safety.mp4` |
| CheckmateBot | `assets/video/chess.mp4` |

**Full YouTube demo:** upload to YouTube as *Unlisted*, copy the ID from the link
(the part after `v=`, e.g. `dQw4w9WgXcQ`) and paste it between the quotes in
`data-youtube=""`. A YouTube ID takes priority over the clip.

If a slot has neither, it stays hidden, so the page never shows an empty box.

Tip: to shrink a clip, run
`ffmpeg -i input.mov -t 12 -vf "scale=1280:-2" -an -c:v libx264 -crf 28 -movflags +faststart output.mp4`

## Update the site later
Edit or replace files in the repository on GitHub; the site refreshes in a minute or two.
