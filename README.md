# Project media

Put each project’s public photos, videos, and optional PDF files in its own folder here. The website does not publish a folder listing automatically: add a project card in `index.html` so visitors can browse the files.

## Add a project

1. Create a folder with a short project name, for example `assets/projects/solar-monitor/`.
2. Add web-ready media files there. Use `.jpg`, `.webp`, or `.png` for photos and `.mp4` (H.264 video with AAC audio) for broad browser support. Keep filenames simple, such as `overview.jpg` and `demo.mp4`.
3. Copy the `<article class="project-card">...</article>` block in `index.html` and update its title, description, labels, and file paths.
4. For video, place a video element in the card media area:

```html
<video controls preload="metadata" poster="assets/projects/solar-monitor/overview.jpg">
  <source src="assets/projects/solar-monitor/demo.mp4" type="video/mp4">
  Your browser does not support embedded video. <a href="assets/projects/solar-monitor/demo.mp4">Open the video</a>.
</video>
```

5. Add a descriptive `alt` text to each project photo. Keep videos reasonably compressed so the site loads well on mobile connections.

The current project files are in `assets/projects/home-automation-controller/` and `assets/projects/car-wash-vendo-machine/` (video and 2D PCB view).
