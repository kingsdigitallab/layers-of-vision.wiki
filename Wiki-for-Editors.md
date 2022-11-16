Welcome to the Layers of Vision wiki.

These collection of documents aims to support editors adding and editing content for the [layersofvision.org](https://layersofvision.org/) site.

## Table of Contents

1. [Markdown](#1-markdown)
2. [Front matter metadata explained](#2-front-matter-metadata-explained)
3. [Special characters and formatting](#3-special-characters-and-formatting)
4. [Content](#4-content)
5. [Styling text in the content section with markdown](#5-styling-text-in-the-content-section-with-markdown)
6. [List of pages with links to edit](#6-list-of-pages-with-links-to-edit)

## 1. Markdown

Files ending with .md are in [markdown format](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax), a simple text-based notation to format the body of your document for the web. Most of the
content of the site is encoded using markdown files as they are easy for non-developers to edit. Editors can ignore other types of files.

The **Front-matter** is an optional section at the beginning of the file used to define metadata associated with the document, like the title of the document, other metadata and, in some cases sections of the page. The Front matter starts and ends with a line consisting of three dashes (---).

Here's an example of a page in markdown:

```c
---
firstName: Bianca
lastName: Raffaella
artistWeb: artistWebsite.ext
artistInsta: artistInstaHandle
artistTwitter: artistInstaHandle
workImage: /assets/img/artists/placeholder.jpg
altText: this will be the alt text of the image linked above
workImage2:
altText2:
workImage3:
altText3:
workImage4:
altText4:
workTitle: In The Rose Garden
year: 2022
workType: Installation of 3D prints and scaffolding
workSize: 250cm x 200cm x 100cm
workDescription: This installation is a triptych of scaled down 3D printed figures of the artist moving through a delineated space. Using the accuracy of digital technology, this piece grants access for the first time for the blind artist to his own body. The figures are framed with layers of scaffolding that are a parody of gallery casements. Through granting every visitor, sight disabled or otherwise, access to the touchable figures, it offers something close to equality of experience.
audioLink: fullUrlforAudio
transcriptLink: fullUrlforTranscript
order: 1
teams:
  - artists
---

This is an example of a text written by [KDL](https://kdl.kcl.ac.uk) in markdown...
```

## 2. Front matter metadata explained

The front matter may vary from page to page. Its metadata are used to handle different information, it can affect functionality as well as display.

A contextual page might only have a couple of fields, for instance `title` and `permalink`, where `title` is the title that will be displayed both on the rendered page and in the `<meta>` attribute under the hood, and `permalink` will be the url to refer to the page.

More elaborate pages have more custom metadata that are used to _assemble_ the layout.

Below is a list of all metadata on an artist page with a note on what fields are required, what optional, what content they accept and their functionality.

* `firstname` - required: First name of the artist
* `lastName` - required: Last name of the artist
* `artistWeb` - optional: the url of the artist's website. Domain name only, no https:// prefix required. Eg. kcl.ac.uk or [www.mypersonalsite.com]().
* `artistInsta` - optional: Instagram handle (no @ - only the username)
* `artistTwitter` - optional: Twitter handle (no @ - only the username)
* `workImage` - optional: link to the image of the work, realtive path. Eg. /assets/img/artists/name-of-the-image.jpg. The image needs to be uploaded beforehand in the artists folder following this path: https://github.com/kingsdigitallab/layers-of-vision/tree/main/frontend/assets/img/artists
* `altText` - optional: alt text to describe the artwork image added in the previous field
* `workImage2`, `workImage3`, `workImage4`, `altText2`, `altText3`, `altText4` - optional: if more than one image is present to show the artwork, three more images can be added in the same way as the previous fields for the image and the alt text
* `workVideoMp4` - optional: If there is a video to be displayed on the artist page, this is the field where the full url of the video file should go if the format is **MP4**
* `workVideoWebm` - optional: If there is a video to be displayed on the artist page, this is the field where the full url of the video file should go if the format is **WEBM**
* `workVideoCaption` - optional: If there is a video on the page, this is the field to host a caption for it
* `workTitle` - required: The title of the artwork
* `year` - required: The year the artwork was created
* `workType` - required: The material description of the artwork. E.g., Installation of 3D prints and scaffolding
* `workSize` - required: The size of the artwork. E.g., 250cm x 200cm x 100cm
* `workDescription` - required: This is the text description of the artwork and the first paragraph that appears on the artist page after the technical details. This is plain text and can't be styled (no bold, no italics, no links).
* `audioLink` - optional: if there is an audio recording to be embedded on the page, this field will need the **full url** of where the audio file is stored (likely to be stored in this repository).
* `transcriptLink` - optional: if there is an audio recording embedded on the page and a trascript is made available, this is where the **full url** of the transcript file should be added (likely in this repository).
* `order` - required: This value determines the order in which the artists are displayed on the 'Artists' page and the order in which a user can navigate through them using the 'prev' and 'next' buttons. **DO NOT EDIT** unless the order needs changing.
* `teams` - required: This field groups the different categories of people. At the moment the only team is `artists`. **DO NOT EDIT** - Removing or changing the team will prevent the page from displaying correctly on the list of artists and it will break the prev/next navigation.

## 3. Special characters and formatting

When adding content to the front matter attributes:

* make sure there is a blank space between the semicolon after the attribute name and the content.<br>
  E.g., `workSize: 30 x 30 cm` and **NOT** `workSize:30 x 30 cm`
* avoid semicolon in the content. The semicolon is the separator that identifies the attribute name (e.g., `workSize`) from its value (e.g., `30 x 30 cm`) - If more semicolons are present in the content, the script will break and the page will not be built.

## 4. Content

Anything added after the front matter, after the three dashes, it's considered "content".

This section can contain both markdown and html tags to style the text and add links.

## 5. Styling text in the content section with markdown

* A single `#` denotes a `<h1>` heading. It shouldn't be needed since all `<h1>`s are dynamically generated.
* A `##` denotes a `<h2>` heading.
* A `###` denotes a `<h3>` heading and so on.
* To separate paragraphs leave a blank line.
* **Bold**: enclose the desired word or paragraph between double stars (asterisks), two at the start, two at the end. E.g., `The word **bold** will be **bold**` = The word **bold** will be **bold**.
* _Italic_: enclose the desired word or paragraph between a single underscore, one at the start, one at the end. E.g., `I am _Italic_` = I am _Italic_.
* Link: to convert a string to a link enclose the text in square brackets and the url between round parenthesis right after. E.g., `[text acts as link](https://layersofvision.org/)` = [text acts as link](https://layersofvision.org/).

## 6. List of pages with links to edit

Click 'Edit' to change content on any of the pages below.

* [Homepage](https://github.com/kingsdigitallab/layers-of-vision/blob/main/frontend/index.md)
* [The Exhibition](https://github.com/kingsdigitallab/layers-of-vision/blob/main/frontend/exhibition/index.md)
* [The individual artist pages](https://github.com/kingsdigitallab/layers-of-vision/tree/main/frontend/people)
* [Visitors info](https://github.com/kingsdigitallab/layers-of-vision/blob/main/frontend/visitors/index.md)
* [Terms and Conditions](https://github.com/kingsdigitallab/layers-of-vision/blob/main/frontend/terms-and-conditions/index.md)
* [Cookies](https://github.com/kingsdigitallab/layers-of-vision/blob/main/frontend/cookies/index.md)
* [Accessibility](https://github.com/kingsdigitallab/layers-of-vision/blob/main/frontend/accessibility/index.md)