# Mattomatii Birthday Surprise 🌻

A mobile-friendly, single-page birthday surprise website. It uses plain HTML, CSS and JavaScript, so it works with GitHub Pages without a build step.

## Personalise it

1. Add three photos to the `assets` folder and name them `photo1.jpg`, `photo2.jpg`, and `photo3.jpg`.
2. In `index.html`, replace each placeholder `<div class="photo placeholder">...</div>` with an image element. Example:

   ```html
   <div class="photo"><img src="assets/photo1.jpg" alt="A favourite memory"></div>
   ```

   Repeat for photo2.jpg and photo3.jpg. You can add more photo blocks if you like.
3. Add a music file named `music.mp3` inside `assets`. Use a track you have permission to share. The music starts after she taps **Open your surprise**; browsers block autoplay before a user interaction.

## Publish with GitHub Pages

1. Create a new public GitHub repository, for example `mattomatii-birthday`.
2. Upload `index.html`, `README.md`, and the `assets` folder to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then click **Save**.
6. Wait for GitHub to publish the site. Your link will look like `https://YOUR-USERNAME.github.io/mattomatii-birthday/`.

Keep the photos and music files in the repository if the page needs to display/play them. Consider using photos she is comfortable sharing; a public GitHub Pages site can be viewed by anyone with the link (and may be discoverable).
