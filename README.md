# Job Warden

A static web prototype for a job information portal. The pages explore a landing page, a dashboard, company profiles, consultancy listings and a discussion view.

## View locally

Use Python 3 to serve the static documents from the repository root.

```sh
python -m http.server 8000 --directory jobwarden
```

Open `http://localhost:8000`. The public flow starts at [index.html](jobwarden/index.html). Several pages reference assets or use prototype links. The login page is an interface mockup and the checkout contains no authentication backend.

The prototype is implemented with HTML, page styles and browser JavaScript. The [backup directory](jobwarden/backup) holds an earlier consultancy page.

Maintained by [Divyansh Saini](https://github.com/Divyansh-114).
