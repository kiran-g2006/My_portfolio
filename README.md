# Kiran G — Personal Portfolio

A responsive, corporate-style dark portfolio built with HTML5, CSS3 and vanilla JavaScript.

## Requirements
- VS Code
- A modern browser (Chrome, Edge, Firefox or Safari)
- Optional: VS Code Live Server extension

## Run locally
1. Extract `kiran-portfolio.zip`.
2. Open the `kiran-portfolio` folder in VS Code (`File → Open Folder`).
3. Open `index.html`.
4. Recommended: install the **Live Server** extension by Ritwick Dey.
5. Right-click `index.html` and choose **Open with Live Server**.
6. The site should open at a local address such as `http://127.0.0.1:5500`.

You can also open `index.html` directly in a browser, although Live Server is recommended while editing.

## Folder structure
```text
kiran-portfolio/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── assets/
│   ├── images/
│   │   └── profile.png
│   └── resume/
│       └── Kiran_G_Resume.pdf
└── README.md
```

## Personal photo
The profile photograph embedded in the supplied resume has been extracted and included as `assets/images/profile.png`. The hero section uses it both as the portrait and as a subtle, darkened background wash. Replace this file with another image using the same filename to update both locations. For best results, use a high-resolution portrait and keep the face near the center of the frame.

To add more personal photographs later, place them in `assets/images/` and update the CSS background layers or add an image element to the relevant section. Only use photographs you own or have permission to use.

## Resume
The supplied resume is included at `assets/resume/Kiran_G_Resume.pdf`. Replace it with your latest PDF while keeping the same filename so the download links continue to work.

## Update project links
The portfolio intentionally does not invent GitHub repositories or live demo URLs. Add actual links by editing the project cards in `index.html` when the repositories or demos are ready.

## Contact form
The contact form validates the fields in JavaScript and opens the visitor's default email application with a pre-filled email to `kirang59923@gmail.com`. It does not send or store messages on a server. For a server-submitted form, connect a backend or a reputable form service and add spam protection.

## Publish with GitHub Pages
1. Create a GitHub repository, for example `kiran-portfolio`.
2. Upload the contents of this folder to the repository root (not the outer ZIP).
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for deployment. GitHub will show the published website URL in the Pages section.

## Publish with Netlify
1. Extract the ZIP.
2. Sign in to Netlify.
3. Choose **Add new site → Deploy manually** (wording may vary).
4. Drag the extracted `kiran-portfolio` folder into the deploy area.
5. Netlify will publish the static site and provide a URL.

## Notes
- Google Fonts and Lucide icons load from external CDNs, so those enhancements require an internet connection.
- All page sections, project details and contact information can be edited in `index.html`.
- Visual styling is in `css/style.css`; interactions are in `js/script.js`.
