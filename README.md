# Vikena Xhemali – personal website

Static personal website hosted on GitHub Pages. No build step, no dependencies: plain HTML, CSS and a few lines of JavaScript.

## Structure

```
.
├── index.html            Main page (edit your content here)
├── 404.html              Custom not-found page
├── assets/
│   ├── style.css         All styling, with automatic dark mode
│   ├── main.js           Footer year
│   ├── favicon.svg       Browser tab icon
│   └── Vikena-Xhemali-CV.pdf   (add your CV here)
├── CNAME.example         Rename to CNAME to enable your custom domain
├── robots.txt, sitemap.xml
└── .github/workflows/pages.yml   Deploys on every push to main
```

## 1. Fill in your content

Open `index.html` and replace everything in `[square brackets]`. Search the project for `[` to find what is left. Also replace `[yourdomain.com]` in `index.html`, `robots.txt` and `sitemap.xml`, and `[username]` with your GitHub username.

Put your CV at `assets/Vikena-Xhemali-CV.pdf`, or delete the "Download CV" button.

## 2. Publish on GitHub Pages

1. Create a new public repository on GitHub. For a free `https://USERNAME.github.io` address, name it exactly `USERNAME.github.io`.
2. Upload these files (or run the commands below).
3. In the repository, go to **Settings → Pages** and set **Source** to **GitHub Actions**.
4. Push to `main`. The workflow in **Actions** publishes the site in about a minute.

```bash
git init -b main
git add .
git commit -m "Initial site"
git remote add origin https://github.com/USERNAME/USERNAME.github.io.git
git push -u origin main
```

## 3. Connect your personal domain

1. Rename `CNAME.example` to `CNAME` and put your domain inside, one line, for example `vikenaxhemali.com`.
2. At your domain registrar, add these DNS records:

| Type  | Host  | Value |
|-------|-------|-------|
| A     | @     | 185.199.108.153 |
| A     | @     | 185.199.109.153 |
| A     | @     | 185.199.110.153 |
| A     | @     | 185.199.111.153 |
| CNAME | www   | USERNAME.github.io |

3. In **Settings → Pages → Custom domain**, enter your domain and save.
4. After DNS finishes updating (minutes to a few hours), tick **Enforce HTTPS**.

Check the current IP addresses in GitHub's documentation: https://docs.github.com/pages/configuring-a-custom-domain-for-your-github-pages-site

Tip: also verify your domain under your GitHub account settings (**Settings → Pages**) to prevent others from taking it over.

## Local preview

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.
