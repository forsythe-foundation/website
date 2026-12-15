# Forsythe Foundation website

This folder contains the complete static website and all of its images. No build process or third-party image hosting is required.

## Upload to GitHub

1. Create or open the public GitHub repository that will host the website.
2. Upload **the contents of this folder** to the root of the repository. `index.html` should appear at the top level, not inside another folder.
3. Commit the uploaded files to the `main` branch.
4. Open **Settings → Pages** in the repository.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Select the `main` branch and the `/(root)` folder, then save.
7. Wait for GitHub to provide the temporary `github.io` website address and confirm that the site loads.

## Connect the foundation's domain

After the temporary address works, enter `www.theforsythefoundation.org` under **Settings → Pages → Custom domain**. GitHub will display the DNS records that need to be added at the domain provider.

Preserve all existing MX and TXT records so the foundation's email continues to work. Enable **Enforce HTTPS** after GitHub finishes verifying the domain and issuing the certificate.

## Future updates

Replace the changed files in the repository and commit them to `main`. GitHub Pages will publish the new version automatically.
