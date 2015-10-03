####Quick Start:

1. Go to [Prose.io](http://prose.io/).
2. Authorize on Github using the [selectusaAdmin](https://github.com/selectusaAdmin) account.
3. Open the repository called **Website**.
4. Choose a file to edit or create a new file.
5. Enter content here. Use the Markdown editor to help format text/images/links. Here is a helpful cheatsheet: https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet
6. Click Preview button on right pane to preview the page. 
7. Update the metadata (optional).
8. Click Save & Commit button on right pane.
9. Visit the live page on **http://selectusa.commerce.gov/your-new-page-permalink** to see changes (may take 5 minutes to load).

---

####Creating New Pages

1. Open the folder directory.
2. (Using Prose) Click "New File".
3. Add some YAML Front matter to the header of the file: 

`---`

`permalink: "selectusa-leadership.html"`

`layout: default`

`title: SelectUSA Leadership`

`published: true`

`---`

4. Add content to the file, preferably in markdown (html also accepted). 
5. Preview, save, and commit changes. 
 
####Replacing Herobox Images

1. Use the Photoshop template to format images to a consistent look and feel
2. Add images to the [images](https://github.com/SelectUSA/website/tree/gh-pages/images) folder
3. Open the [_includes](https://github.com/SelectUSA/website/tree/gh-pages/_includes) folder
4. Open the file called [herobox](https://github.com/SelectUSA/website/blob/gh-pages/_includes/herobox)
5. Replace the image sources and descriptions with new images

####Replacing the Summit Banner

1. Open the [_includes](https://github.com/SelectUSA/website/tree/gh-pages/_includes) folder
2. Open the file called [banner](https://github.com/SelectUSA/website/blob/gh-pages/_includes/banner)
3. Replace the image source with the new image

####Editing Map Links

1. Open the [_includes](https://github.com/SelectUSA/website/tree/gh-pages/_includes) folder
2. Open the file called [map](https://github.com/SelectUSA/website/blob/gh-pages/_includes/map)
3. Edit titles and links