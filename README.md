# Al Fursan Equestrian Academy, website concept

A static website (plain HTML, CSS and a little JavaScript) for Al Fursan Equestrian Academy, Dhaka. No build step.

## Run locally

Open the folder in VS Code, install the **Live Server** extension, then right-click `index.html` and choose **Open with Live Server**. Or run `npx serve` in the folder.

## Structure

```
index.html     all pages (home, riding lessons, archery, trail rides) in one file
images/        every photo, the logo and the hero video
```

Pages are switched with the URL hash: `#riding`, `#archery`, `#trails`. Home sections: `#experiences`, `#groups`, `#gallery`, `#visit`.

## Hero video

- `images/hero.mp4`: silent looping background (H.264, 1280 wide, about 3 MB). It is the supplied video with the opening title card and black gap trimmed off.
- `images/hero-poster.jpg`: still image shown while the video loads, to people who prefer reduced motion, and in link previews.
- To change it, replace both files with the same names. Keep the video muted and under about 5 MB so phones load it quickly.
- Visitors can pause it with the button in the corner.

## Photos

Every photo is used with `object-fit: cover`, so it is cropped to fit its frame. Some photos have a focus point set inline with `style="object-position: ..."` in `index.html`. If a face is cut off after you swap a photo, adjust that value.

| File | Used for |
|---|---|
| `logo.jpg` | Menu bar, footer, browser tab icon (square, 512x512 ideal) |
| `riding-sunset.jpg` | Riding lessons card and page header |
| `archery-line.jpg` | Archery card, archery page |
| `archery-group.jpg` | Archery page header, gallery |
| `night-ride.jpg` | Trail rides card and page header |
| `child-rider.jpg` | Joy rides card, riding and trail pages |
| `rider-cheering.jpg` | Horse feeding card, trail page |
| `night-portrait.jpg` | Photo and video sessions card |
| `group-visit.jpg` | Group visits section, archery page |
| `sunset-instructor.jpg` | Gallery, riding and trail pages |
| `rider-black-horse.jpg` | Gallery, riding page |
| `white-horse-rearing.jpg`, `fire-night.jpg`, `flag.jpg` | Gallery (flag also on archery page) |

Replace a file using the same name and every place that uses it updates. Export as JPG at about 80% quality, up to 1800 px wide.

## Layout width

The menu bar, sections and footer share one width, set by `--max` and `--pad` near the end of the `<style>` block.

## Deploy (Vercel)

1. Push this repo to GitHub (private is recommended).
2. In Vercel choose Add New, then Project, and import the repo.
3. Framework Preset: **Other**. Leave build command and output directory empty.
4. Deploy. Every push to `main` redeploys.

Vercel's free Hobby plan is for non-commercial personal use. Host the finished site on a plan that allows commercial use.

## Concept-stage checklist

- `index.html` has `<meta name="robots" content="noindex">`. Remove it when the academy approves the site.
- The footer says "Website concept". Update it for launch.
- Confirm with the academy: prices, schedules, intake dates, hours, age limits, equipment.
- After deploying, change the `og:image` URL in `<head>` to the full address (for example `https://your-site.vercel.app/images/hero-poster.jpg`) so link previews show the photo.
- Use the academy's photos and video publicly only with their permission.
