# santhi_d.github.io

Personal portfolio, built with Jekyll on GitHub Pages (no build step needed: Pages builds it on push).

## Where things live

| What | File |
| --- | --- |
| Name, email, LinkedIn, GitHub, resume link | `_config.yml` |
| Home page headline, experience, education | `_data/profile.yml` |
| Top menu | `_data/navigation.yml` |
| Shared page shell (head, menu, footer) | `_layouts/default.html`, `_includes/` |
| Project write-ups | `_projects/*.md` (`category: technical` or `other`) |
| Notes | `_notes/*.md` |
| Images | `assets/images/` |
| Styles | `assets/css/style.css` |

Add a Markdown file to `_projects/` or `_notes/` and it shows up on the matching list page automatically, newest first.

## Preview locally

```sh
bundle install
bundle exec jekyll serve
```
