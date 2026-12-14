# Bahaya Narkoba bagi Kesehatan

A basic HTML project for practicing navigation with the anchor (`<a>`) element.

The project contains an article in [index.html](index.html) about the health risks of drug misuse and the three narcotic classifications based on dependence risk. Words in the article are linked to entries in the [dictionary](dictionary) folder.

## Features

- Uses the HTML5 document structure.
- Displays headings, paragraphs, lists, text formatting, and external sources.
- Describes narcotic classifications 1, 2, and 3.
- Demonstrates internal navigation using the `<a>` element.
- Provides separate dictionary pages for:
  - [Kecanduan](dictionary/kecanduan.html)
  - [Ketergantungan](dictionary/ketergantungan.html)
  - [Narkotik](dictionary/narkotik.html)
  - [Pengobatan](dictionary/pengobatan.html)
- Includes preview images of the main page and every dictionary page.

## Anchor Element Usage

From [index.html](index.html), a relative link to a dictionary page should be written with the folder name:

```html
<a href="dictionary/narkotik.html">Narkotika</a>
```

From a page inside [dictionary](dictionary), a link back to [index.html](index.html) should use `../`:

```html
<a href="../index.html">Kembali ke pembahasan</a>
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
