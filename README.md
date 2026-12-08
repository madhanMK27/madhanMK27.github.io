# Madhan's Portfolio — Website & GitHub Pages Setup

## Website identity
- Website title: **Madhan's Portfolio**
- GitHub username from your supplied profile link: `madhanMK27` (GitHub usernames are case-insensitive)
- Recommended GitHub Pages address: `https://madhanmk27.github.io/`
- Required repository name: `madhanMK27.github.io`

The website title is **Madhan's Portfolio**. The header logo and browser-tab favicon both use a single **M** mark. The favicon file is `assets/favicon.svg`.

## 1. Open the website on your computer
1. Download and extract this ZIP.
2. Install Visual Studio Code: https://code.visualstudio.com/
3. In VS Code choose **File → Open Folder** and select the extracted `madhan-portfolio` folder.
4. Install the **Live Server** extension by Ritwick Dey.
5. Right-click `index.html` and select **Open with Live Server**.

## 2. Create the GitHub repository
1. Sign in to https://github.com/ using the account whose profile is `github.com/madhanMK27`.
2. Click **+ → New repository**.
3. Set the repository name exactly to `madhanMK27.github.io`.
4. Choose **Public**, then click **Create repository**.
5. In the new repository choose **Add file → Upload files**.
6. Upload the website files and folders: `index.html`, `styles.css`, `script.js`, `README.md`, and the complete `assets` folder. Upload the contents, not the ZIP file.
7. Click **Commit changes**.

## 3. Enable GitHub Pages hosting
1. Open the repository's **Settings** tab.
2. Choose **Pages** in the left sidebar.
3. Under **Build and deployment**, set Source to **Deploy from a branch**.
4. Choose branch **main** and folder **/(root)**.
5. Click **Save**.
6. Wait a few minutes. The published site should be at `https://madhanmk27.github.io/`. GitHub may take several minutes to publish the first time.

## 4. How to update later
- Website words and links: edit `index.html`.
- Colors, fonts and layout: edit `styles.css`.
- Menu and animations: edit `script.js`.
- Header/browser logo: edit `assets/favicon.svg` (browser tab) and the `.brand-mark` element in `index.html` (header).
- To publish changes, upload the changed files to the same repository and commit them. Your URL remains the same.

## 5. About the website URL
The URL `https://madhanmk27.github.io/` is based on your GitHub username and the special repository name `madhanMK27.github.io`. You do not type this URL into the HTML. GitHub Pages creates it when you publish the correctly named repository. If you prefer a different URL such as `madhankumar27.com`, you would need to register that domain and connect it in GitHub Pages; availability and cost vary.

## Notes
- This is a static site; no paid hosting or backend is required.
- The contact email button uses `mailto:`. No Google Form is required.
- Check all public contact details before publishing.
- Fonts and technology icons load from external CDNs, so an internet connection is needed for those assets.
