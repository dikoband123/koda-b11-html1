# Bahaya Narkoba bagi Kesehatan

A basic HTML project for practicing navigation with the anchor (`<a>`) element.

The project contains an article in [index.html](index.html) about the health risks of drug misuse and the three narcotic classifications based on dependence risk. Words in the article are linked to entries in the [dictionary](dictionary) folder.

## Features

- Uses the HTML5 document structure with `lang="id"` and `charset="UTF-8"`.

- Sets a light blue background on every page with `bgcolor="lightblue"` on `<body>`.

- Displays an image on the main page with the `<img>` element (`src`, `alt`, `height`).

- Separates each section with a dark blue horizontal rule (`<hr color="darkblue">`).

- Shows the list of narcotics with square bullets (`<ul type="square">`).

- Displays headings, paragraphs, lists, text formatting, and external sources.

- Describes narcotic classifications 1, 2, and 3.

- Demonstrates internal navigation using the `<a>` element.

- Provides separate dictionary pages for:
  - [Kecanduan](dictionary/kecanduan.html)
  - [Ketergantungan](dictionary/ketergantungan.html)
  - [Narkotik](dictionary/narkotik.html)
  - [Pengobatan](dictionary/pengobatan.html)
  
- Includes preview images of the main page and every dictionary page.

## HTML Attributes Used

### Main page ([index.html](index.html))

- `<html lang="id">` Sets the document language to Indonesian

- `<meta>`, `name`, `content`, `description`, and `viewport` Describes the page and makes it responsive

- `<meta charset="UTF-8">` Sets the character encoding

- `<body bgcolor="lightblue">` Colors the page background

- `<img src="image.jpg">` Points to the image file

- `<img alt="Kecanduan Narkoba">` Shows alternative text if the image fails to load

- `<img height="380px">` Sets the image height

- `<hr color="darkblue">` Colors the horizontal rule that separates sections

- `<ul type="square">` Changes the bullet shape to a square

- `<a target="_blank">` Opens source links in a new tab

### Dictionary pages ([dictionary](dictionary))

- `<body bgcolor="lightblue">` Colors the page background

- `<hr color="darkblue">` Colors the line under the heading

- `<font color="purple">` Marks the word class or field label (`n`, `v ki`, `Dik`)

- `<font color="blue"` Marks the example sentence

- `<a target="_blank"` Opens the KBBI source link in a new tab

Text formatting on these pages uses the `<mark>`, `<b>`, `<i>`, and `<u>` elements, while the main page also uses `<strong>`.

> `bgcolor`, `<font>`, `color` on `<hr>`, and `type` on `<ul>` are obsolete in HTML5 and kept here only for learning purposes. CSS should be used instead in a real project.

## Anchor Element Usage

From [index.html](index.html), a relative link to a dictionary page should be written with the folder name:

```html
<a href="dictionary/narkotik.html">Narkotika</a>
```

From a page inside [dictionary](dictionary), a link back to [index.html](index.html) should use `../`:

```html
<a href="../index.html">Kembali ke pembahasan</a>
```

Source links point to external websites and open in a new tab:

```html
<a href="https://kbbi.web.id/narkotik" target="_blank">https://kbbi.web.id/narkotik</a>
```

## Preview

### Main Page

![Halaman utama](preview.png)

---

### Dictionary Pages

### Kecanduan

![Arti kata kecanduan](kecanduan.png)

### Ketergantungan

![Arti kata ketergantungan](ketergantungan.png)

### Narkotik

![Arti kata narkotik](narkotik.png)

### Pengobatan

![Arti kata pengobatan](pengobatan.png)
