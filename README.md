# Loeppky Family on Lummi Island

This repository hosts the family site for Compass Rose, Searenity, and Migley.

| Page | Edit this file |
| --- | --- |
| Family home page | [site/index.html](site/index.html) |
| Compass Rose | [site/compass-rose/index.html](site/compass-rose/index.html) |
| Searenity | [site/searenity/index.html](site/searenity/index.html) |
| Migley | [site/migley/index.html](site/migley/index.html) |

## Updating the site

On GitHub, open the page you want to change and click the pencil icon. For a review before publishing, choose **Create a new branch** when committing, then open a pull request. The **Check and publish site** workflow checks HTML, CSS, photo metadata, and file sizes. Changes on `main` publish automatically after the checks pass. See **Actions** for check results and deployment status.

To preview locally, run `python3 -m http.server 8000 --directory site` from the repository root and open [localhost:8000](http://localhost:8000/).

Keep links to other pages and files relative so the site also works in a local preview. Before uploading photos, orient them correctly, confirm they're suitable for public sharing, and remove metadata with `python3 tools/strip-metadata.py path/to/photo.jpg`. Everything in this repository's history is public.

To replace the homepage photo, add the new image to `site/images/` and update the image's path, dimensions, and description in `site/index.html`.

## Hosting

The site publishes through GitHub Actions in **Settings → Pages**. The intended public address is [lummi.loeppky.com](https://lummi.loeppky.com/). Its Route 53 record is a CNAME from `lummi.loeppky.com` to `loeppkyfamily.github.io`.

The house sections were imported from two older sites, now archived: [BigLep/compassroseonlummi.com](https://github.com/BigLep/compassroseonlummi.com) and [BigLep/searenityonlummi.com](https://github.com/BigLep/searenityonlummi.com).
