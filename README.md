# HTML & CSS Mastery

Repository pembelajaran HTML, CSS, Responsive Design, Web Accessibility, UI Components, dan Full Web Projects dari dua course Udemy yang disusun ke dalam **11 modul bertopik** dengan penamaan folder natural berurutan abjad (`core-html/` → `web-projects/`) + folder **`notes/`**.

![HTML & CSS Mastery Banner](<img width="640" height="640" alt="image" src="https://github.com/user-attachments/assets/501784af-d0ff-4616-9e89-6004b8e324b5" />)

## Courses Covered & Origin Legend

| Tag | Original Folder | Course Name | Status |
| :--- | :--- | :--- | :--- |
| **`[BR]`** | `build-responsive-real-html-css` | [Build Responsive Real-World Websites with HTML and CSS](https://www.udemy.com/course/design-and-develop-a-killer-website-with-html5-and-css3/) | Done |
| **`[MH]`** | `modern-html-css-sass` | [Modern HTML & CSS From The Beginning (Including Sass)](https://www.udemy.com/course/modern-html-css-from-the-beginning/) | Done |
| **`[BR + MH]`** | Merged topics | Materi sejenis yang digabungkan dari kedua course | Done |

---

## Running Locally

Buka **Curriculum Hub** ([index.html](./index.html)) melalui static HTTP server agar semua demo, gambar, dan filter berjalan mulus:

```sh
python3 -m http.server 8000
# Buka http://localhost:8000/index.html
```

Atau menggunakan Bun:

```sh
bunx serve .
```

---

## Module Structure Overview (Alphabetical Progression)

Nama folder modul disusun tanpa prefix angka menggunakan urutan abjad natural (`a` → `z`) yang mengikuti alur belajar dari dasar hingga full project:

| Order | Directory | Origin | Focus |
| :--- | :--- | :--- | :--- |
| **1** | [`core-html/`](./core-html/) | `[BR + MH]` | Semantic HTML5, typography, links, tables, media, SVG, iframe, `<popover>`, `<details>` |
| **2** | [`forms-and-inputs/`](./forms-and-inputs/) | `[MH]` | Inputs, checkboxes/radios, `<datalist>`, validation, styled auth & contact forms |
| **3** | [`fundamentals-css/`](./fundamentals-css/) | `[BR + MH]` | Box model, cascade, colors, fonts, positioning, float/clearfix, shadows, menus |
| **4** | [`intermediate-css/`](./intermediate-css/) | `[MH]` | `:is()`, `:where()`, `:has()`, `:nth-child()`, custom properties, `calc()`, nesting, sticky nav |
| **5** | [`layout-flexbox/`](./layout-flexbox/) | `[BR + MH]` | Flex basics, ordering, blog layout, responsive challenge |
| **6** | [`layout-grid/`](./layout-grid/) | `[BR + MH]` | Grid tracks, named lines, `grid-template-areas`, `minmax()`, `auto-fit`, challenges |
| **7** | [`responsive-design/`](./responsive-design/) | `[MH]` | `em`/`rem`, dynamic viewport units (`dvh`), media queries, container queries & `cqi` |
| **8** | [`transitions-and-animations/`](./transitions-and-animations/) | `[MH]` | Transitions, 2D/3D transforms, rotating cube, keyframes, JS triggers, mobile drawer |
| **9** | [`user-accessibility/`](./user-accessibility/) | `[MH]` | ARIA attributes, `aria-expanded` disclosure, screen reader landmarks & skip links |
| **10** | [`visual-components/`](./visual-components/) | `[BR + MH]` | 9 komponen UI standalone (Accordion, Carousel, Data Table, Pagination, Hero, App Shell, Product Card, Shoe Cards, Pricing Cards) |
| **11** | [`web-projects/`](./web-projects/) | `[BR + MH]` | 6 project website lengkap (Chair Shop, Bono Sign Up, Lumina Creative, EdgeLedger Finance, Leno App, Tutor Courses) |
| **—** | [`notes/`](./notes/) | `[BR + MH]` | Konsolidasi PDF (`pdfs/`), diagram PNG (`diagrams/`), dan catatan belajar (`markdown/`) |

---

## Detailed Mapping by Original Course

### 1. Dari `build-responsive-real-html-css` (`[BR]`)

- **HTML & CSS Fundamentals**:
  - [`core-html/basic-structure/`](./core-html/basic-structure/index.html) *(digabung dengan `[MH]`)*
  - [`core-html/links-and-images/blog.html`](./core-html/links-and-images/blog.html)
  - [`core-html/semantic-html/article.html`](./core-html/semantic-html/article.html) *(The Code Magazine HTML)*
  - [`fundamentals-css/blog-article-styled/`](./fundamentals-css/blog-article-styled/index.html) *(The Code Magazine CSS)*
  - [`fundamentals-css/float-and-alignment/`](./fundamentals-css/float-and-alignment/index.html) *(digabung dengan `[MH]`)*
- **Layouts (Flexbox & CSS Grid)**:
  - [`layout-flexbox/basics/`](./layout-flexbox/basics/index.html) *(digabung dengan `[MH]`)*
  - [`layout-flexbox/blog-layout/`](./layout-flexbox/blog-layout/index.html) *(The Code Magazine Flexbox)*
  - [`layout-grid/basics/`](./layout-grid/basics/index.html)
  - [`layout-grid/blog-layout/`](./layout-grid/blog-layout/index.html) *(The Code Magazine CSS Grid)*
- **UI Components (`visual-components/`)**:
  - [`accordion/`](./visual-components/accordion/index.html)
  - [`carousel/`](./visual-components/carousel/index.html)
  - [`data-table/`](./visual-components/data-table/index.html)
  - [`pagination/`](./visual-components/pagination/index.html)
  - [`hero-section/`](./visual-components/hero-section/index.html) *(Omnifood Hero)*
  - [`app-layout/`](./visual-components/app-layout/index.html) *(Webmail App Layout)*
  - [`product-card/`](./visual-components/product-card/index.html) *(Converse Chuck Taylor Challenge)*
- **Full Project (`web-projects/`)**:
  - [`chair-shop/`](./web-projects/chair-shop/index.html) *(Lisbon Chair Shop)*
- **Study Notes & Diagrams**:
  - [`notes/pdfs/`](./notes/pdfs/) — `all-design-guidelines.pdf`, `theory-lectures-v2-compressed.pdf`, `types-category-design.pdf`
  - [`notes/diagrams/html-css-fundamentals/`](./notes/diagrams/html-css-fundamentals/) — `box-model.png`, `conflict-between-selectors.png`, `element-block-level.png`, `element-inline-level.png`, `final-element-width-and-height.png`
  - [`notes/markdown/html-article-draft.txt`](./notes/markdown/html-article-draft.txt)

### 2. Dari `modern-html-css-sass` (`[MH]`)

- **HTML, Forms & Accessibility**:
  - [`core-html/`](./core-html/) — seluruh 13 materi HTML & elemen modern lainnya + bagian `basic-structure`
  - [`forms-and-inputs/`](./forms-and-inputs/) — seluruh 9 materi form input, datalist, validation & styling
  - [`user-accessibility/`](./user-accessibility/) — seluruh 3 materi (`aria-attributes`, `aria-expanded`, `screen-reader-testing`)
- **CSS Fundamentals, Selectors, Responsive & Animations**:
  - [`fundamentals-css/`](./fundamentals-css/) — seluruh 10 materi CSS dasar lainnya + bagian `float-and-alignment`
  - [`intermediate-css/`](./intermediate-css/) — seluruh 10 materi modern CSS (`:is()`, `:where()`, `:has()`, nesting, variables, `calc()`, sticky navbar)
  - [`layout-flexbox/`](./layout-flexbox/) — `basics` *(merged)*, `flex-order`, `layout-challenge`
  - [`layout-grid/`](./layout-grid/) — `columns-and-rows`, `align-and-justify`, `spanning-and-named-lines`, `template-areas`, `repeat-minmax-autofit`, `responsive-grid`, `challenge-1`, `challenge-2`
  - [`responsive-design/`](./responsive-design/) — seluruh 5 materi (`em-rem-units`, `viewport-units`, `media-queries`, `container-queries`, `container-units`)
  - [`transitions-and-animations/`](./transitions-and-animations/) — seluruh 9 materi (`transitions`, `transforms-2d`, `absolute-centering`, `transforms-3d`, `rotating-cube-3d`, `keyframes-basics`, `keyframes-advanced`, `js-triggered-animation`, `hamburger-menu`)
- **UI Components (`visual-components/`)**:
  - [`shoe-collection-cards/`](./visual-components/shoe-collection-cards/index.html)
  - [`pricing-cards/`](./visual-components/pricing-cards/index.html)
- **Full Projects (`web-projects/`)**:
  - [`bono-signup/`](./web-projects/bono-signup/index.html)
  - [`lumina-creative/`](./web-projects/lumina-creative/index.html)
  - [`edgeledger-finance/`](./web-projects/edgeledger-finance/index.html)
  - [`leno-app/`](./web-projects/leno-app/index.html)
  - [`tutor-courses/`](./web-projects/tutor-courses/index.html)
- **Study Notes & Diagrams**:
  - [`notes/diagrams/html-css-fundamentals/`](./notes/diagrams/html-css-fundamentals/) — `different-semantic-with-non-semantic.png`, `filter-property-explain.png`, `vendor-prefixes-explain.png`
  - [`notes/diagrams/animations/`](./notes/diagrams/animations/) — `common-animatible-properties.png`, `transform-property.png`, `transition-vs-animations.png`
  - [`notes/diagrams/accessibility/`](./notes/diagrams/accessibility/) — sub-folder `aria-attributes/` (8 PNG) & `web-accessibility/` (5 PNG)
  - [`notes/markdown/`](./notes/markdown/) — seluruh 8 catatan `.md` (`beda-em-dan-rem.md`, `block-and-inline-notes.md`, `css-notes.md`, `html-forms-notes.md`, `list-semantic-element.md`, `position-description.md`, `size.md`, `vendor-prefixes.md`)

---

## Preserved Assets & Diagrams Layout

Tidak ada gambar/aset media dari repo lama yang dihapus — seluruh aset tetap dipertahankan dan ditempatkan sesuai konteksnya:

1. **Diagram & Slide Catatan** (`notes/diagrams/`) — dikelompokkan per topik agar mudah dicari:
   - `notes/diagrams/html-css-fundamentals/` (8 diagram box model, block/inline, selectors, filter, vendor prefixes)
   - `notes/diagrams/animations/` (3 diagram transform, transition, animatable properties)
   - `notes/diagrams/accessibility/aria-attributes/` & `notes/diagrams/accessibility/web-accessibility/` (13 diagram ARIA & accessibility)
2. **Aset Lokal Tiap Materi & Project** — gambar demo (`img/`, `images/`, atau file lokal di folder lesson/component/project seperti `visual-components/carousel/img_maria.jpg`, `visual-components/product-card/img_challenge.jpeg`, `web-projects/*/images/`) tetap menyatu di direktori masing-masing supaya setiap halaman bisa dibuka secara mandiri tanpa broken image.
