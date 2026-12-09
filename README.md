# Al Fursan Equestrian Academy, website concept

A static website (plain HTML, CSS and a little JavaScript) for Al Fursan Equestrian Academy, Dhaka. No build step.

## Run locally

Open the folder in VS Code, install the **Live Server** extension, then right-click `index.html` and choose **Open with Live Server**. Or run `npx serve` in the folder.

## Structure

```
index.html     all pages (home, riding lessons, archery, trail rides) in one file
images/        every photo used on the site
```

Pages are switched with the URL hash: `#riding`, `#archery`, `#trails`. Home sections: `#experiences`, `#groups`, `#gallery`, `#visit`.

## Replacing photos

Save the new photo into `images/` **with the same file name** and every place that uses it updates. All images are cropped to fit with `object-fit: cover`, so keep the subject near the middle.

| File | Used for | Suggested size |
|---|---|---|
| `hero.jpg` | Home hero background, link preview | 1920x1080 or larger, landscape. Rider on the left third, calm space on the right for the text |
| `logo.jpg` | Logo in the menu bar and browser tab | 512x512, square |
| `city.jpg` | Riding lessons card and page header | 1600x800 (2:1) |
| `archgirls.jpg` | Archery card | 1200x900 (4:3) |
| `trail.jpg` | Trail rides card and page header | 1200x900 (4:3) |
| `whitehorse.jpg` | Joy rides card | 1200x900 (4:3) |
| `bonding.jpg` | Horse feeding card | 1200x900 (4:3) |
| `signature.jpg` | Photo sessions card | 1200x900 (4:3) |
| `group.jpg` | Group visits section, archery page | 1400x875 (16:10) |
| `sunset.jpg` | Large gallery tile, riding and trail pages | 1400x1200 or larger |
| `training.jpg`, `grass.jpg` | Gallery, riding page | 1200x900 (4:3) |
| `archgroup.jpg`, `archman.jpg` | Gallery, archery page | 1200x900 (4:3) |

Export as JPG at about 80% quality and keep each file under 300 KB so the site stays fast on phones.

If the rider in the new hero photo is cut off, change `--hero-pos` in the `.hero` rule (for example `20% center`).

## Layout width

The menu bar, hero, every section and the footer share one width, set by `--max` and `--pad` at the end of the `<style>` block.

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
- After deploying, change the `og:image` URL in `<head>` to the full address (for example `https://your-site.vercel.app/images/hero.jpg`) so link previews show the photo.
- Use the academy's photos publicly only with their permission.
