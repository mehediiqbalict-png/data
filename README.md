# Enabling GitHub Pages

To enable GitHub Pages for your repository, follow these steps:

1. **Go to your repository on GitHub.**

2. **Click on the "Settings" tab.**

3. **Scroll down to the "GitHub Pages" section.** You can find this section in the left sidebar under "Code and automation".

4. **Select the source for your GitHub Pages site.** You can choose:
   - **None** (to disable GitHub Pages)
   - **Main branch** (for publishing directly from the main branch)
   - **Main branch /docs folder** (if you want to host your site from a folder named `docs` within the main branch)

5. **Click on "Save".**

6. **Wait for a few minutes for the site to be published.** Once published, you will see a link to your new GitHub Pages site.

---

# Customizing Your Website

1. **Add HTML/CSS Files:**  You can customize your GitHub Pages site by adding HTML and CSS files to the root directory of your repository or to the `docs` folder, depending on what you chose as your source.

2. **Create an `index.html` file:**  This will be the main page of your site. You can create and edit this file to set up the layout, content, and styles of your homepage.

3. **Use Markdown Files:**  You can also create `.md` files that will be converted to HTML automatically when your site is built. For example, `about.md` can be accessed at `/about` on your site.

4. **Link to Your CSS:**  If you have stylesheets, make sure to link them in your HTML files properly. Example:
   ```html
   <link rel="stylesheet" href="styles.css">
   ```

5. **Test Locally:**  It's a good idea to test your site locally with a simple web server. You could use tools like Jekyll to see how your changes look before pushing them to GitHub.

6. **Push Your Changes:** Once you are happy with your changes, make sure to commit and push them to your GitHub repository.

7. **Check Your Live Site:** After pushing changes, wait a few moments and then check the published GitHub Pages site to see your updates live! 

---  

For further customization options and to learn more about GitHub Pages, visit the [GitHub Pages documentation](https://docs.github.com/en/pages).