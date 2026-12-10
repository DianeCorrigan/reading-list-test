# SMART Schools Trust Recommended Reading

A searchable, filterable reading list for the trust website. It is a static page, so it can be hosted free on GitHub Pages and shown on the Juniper site through an iframe or a link.

## Files

| File | What it is |
|---|---|
| `index.html` | The page. You should not need to edit this to add titles. |
| `books.csv` | The reading list. Every title, theme and review link lives here. |
| `smart-logo.png` | Trust logo (downscaled copy). |

## Publishing on GitHub Pages

1. Create a new public repository (for example `reading-list`) and upload the three files.
2. Go to **Settings > Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. After a minute or two the page is live at `https://<account>.github.io/reading-list/`.

## Adding it to the trust website

Paste this into an HTML or embed block on the Juniper page:

```html
<iframe src="https://<account>.github.io/reading-list/"
        title="SMART Schools Trust recommended reading list"
        style="width:100%; height:1400px; border:0;"
        loading="lazy"></iframe>
```

If Juniper does not allow iframes, link to the page with a button instead.

**Optional auto-height.** The page reports its height to the parent page. If Juniper allows a script on the page, this removes the inner scroll bar:

```html
<script>
window.addEventListener("message", function (e) {
  if (e.origin !== "https://<account>.github.io") return;
  if (e.data && e.data.smartReadingListHeight) {
    document.querySelector('iframe[title^="SMART Schools Trust recommended"]').style.height =
      (e.data.smartReadingListHeight + 20) + "px";
  }
});
</script>
```

## Linking straight to a filtered view

Filters are saved in the address, so you can link to a ready-filtered list from anywhere on the site:

- `?theme=SEND` shows SEND titles
- `?theme=Leadership&list=Staff+recommendation` shows staff-recommended leadership titles
- `?reviewed=1` shows staff-reviewed titles only

## Updating the list (by hand)

Open `books.csv` in Excel, make changes, then **Save As > CSV UTF-8**. Upload it to the repository to replace the old one. The page updates within a few minutes.

| Column | Notes |
|---|---|
| Title | Required |
| Author | Leave blank if unknown |
| ISBN | Optional. The book's ISBN (10 or 13 digits; hyphens are fine). The page uses it to show the cover from Open Library. Format this column as **Text** in Excel before typing, or Excel turns long numbers into 9.78E+12 and the cover will not load. |
| Type | Book, Podcast, Article, Website, Video and so on. The type filter appears automatically once there is more than one type. |
| Themes | Separate themes with a semicolon, for example `SEND; Wellbeing`. A new theme appears as a filter automatically. Check spelling, because `Wellbeing` and `Well-being` would show as two separate themes. |
| Source | `Staff recommendation` or `Wider leadership reading` |
| Description | Optional blurb, shown when someone opens "About this book" on the card. Leave a blank line between paragraphs. Write it in your own words, or use the staff member's own words; do not copy the publisher's blurb or Amazon text, as these are copyrighted. If this is blank, the button does not appear. |
| Review | Either the name of a review file in the `reviews` folder (for example `reviews/fish.md`), which opens the review on the page itself, or a full web link to a review hosted elsewhere. Filling this in marks the title as a staff review. |
| Reviewed by | Name shown on the review button |
| Review date | Date of the review, written as dd-MM-yyyy |
| Buy or view link | Optional link for podcasts, websites or articles |
| Cover image | Optional. For books with no cover on Open Library: upload a JPG or PNG to a `covers` folder and put its name here, for example `covers/the-lone-sendco.jpg`. This takes priority over the ISBN. |

Covers only appear once at least one book has an ISBN or cover image. Books with neither show a black tile with the first letter of the title.

## Adding a full review

Reviews are kept as simple text files in the `reviews` folder, one file per book. When someone clicks **Read the review**, the card widens and the review opens in place on the page, so it works inside the iframe.

1. Copy `reviews/TEMPLATE.md` and name the copy after the book: lower case, with hyphens instead of spaces, for example `the-lone-sendco.md`. Only use letters, numbers and hyphens in the name.
2. Paste the review text in, leaving a blank line between paragraphs. The template shows how to add subheadings, bold, bullet points, quotations and links.
3. Upload it to the `reviews` folder on GitHub (open the folder, then **Add file > Upload files**).
4. In `books.csv`, put `reviews/the-lone-sendco.md` in the **Review** column for that book and fill in **Reviewed by** and **Review date**.

Each review has its own link that opens the page with that review showing, for example `?review=the-lone-sendco`. This is useful for newsletters and social posts.
