1. Access [Prose.io](http://prose.io/) 
2. Authorize on Github using the [selectusaAdmin](https://github.com/selectusaAdmin) account
3. Open the Website repository
4. Chose the file to edit or create a new file
5. Use the Markdown editor to format content. Here is a helpful cheatsheet: https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet
6. Preview the changes 
7. Update the metadata (optional)
8. Save & Commit the changes 
9. Visit the live page to see changes (may take up to 5 minutes) 

####Creating New Pages

1. Open the folder directory
2. (Using Prose) Click "New File" 
3. Add some YAML Front matter to the header of the file: 

`---`

`permalink: "selectusa-leadership.html"`

`layout: default`

`title: SelectUSA Leadership`

`published: true`

`---`

4. Add content to the file, preferably in markdown (html also accepted). 
5. Preview, save, and commit changes. 

####Creating New Event Pages

1. Open the "events/_posts" folder
2. (Using Prose) Click "New File" 
3. Add some YAML Front matter to the header of the file (notice the additional meta data fields_: 

`---`

`permalink: "selectusa-leadership.html"`

`layout: default`

`title: SelectUSA Leadership`

`date-display-start: Mon, 03/23/2015`  - Required

`date-display-end: Tue, 03/24/2015` - Optional

`location-value:  Washington, DC`  - Required - Additional cities can be added using a comma.

`section: events` - Required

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