# Dhruvil Usadad — AI & Data Science Portfolio

A responsive dark navy / blue / gold personal portfolio website.

## Preview locally
Open `index.html` in a modern browser. Internet is needed for the Google Fonts import; the rest of the site is static.

## Add your profile photo
Put your portrait photo at `assets/profile.jpg`. The photo is cropped into a circle automatically. If it is missing, the site shows a DU placeholder.

## Update projects
Edit `projects.js`. Add another object to the `projects` array using this format:

```js
{
  name: 'Project name',
  type: 'PROJECT CATEGORY',
  description: 'One or two lines about what it does.',
  tech: ['Python', 'Machine Learning'],
  github: 'https://github.com/yourname/repository',
  demo: 'https://your-live-demo.example.com',
  symbol: '✳'
}
```

Use an empty string for `github` or `demo` if you do not have that link.

## Update experience and certificates
Edit the relevant HTML sections in `index.html`. Only publish verified dates, titles and responsibilities. The current entries intentionally avoid adding unconfirmed dates or claims.

## Publish free with GitHub Pages
1. Create a new public GitHub repository named `dhruvilusdad.github.io` (if available).
2. Upload all files and folders from this project, preserving the structure.
3. In repository Settings → Pages, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
4. GitHub will publish the site at `https://dhruvilusdad.github.io/` after the deployment finishes.

The website is a starter draft. Review contact details, experience descriptions, project links and certificate details before publishing it publicly.
