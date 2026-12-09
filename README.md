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
| Type | Book, Podcast, Article, Website, Video and so on. The type filter appears automatically once there is more than one type. |
| Themes | Separate themes with a semicolon, for example `SEND; Wellbeing`. A new theme appears as a filter automatically. Check spelling, because `Wellbeing` and `Well-being` would show as two separate themes. |
| Source | `Staff recommendation` or `Wider leadership reading` |
| Description | Optional blurb, shown when someone opens "About this book" on the card. Leave a blank line between paragraphs. Write it in your own words, or use the staff member's own words; do not copy the publisher's blurb or Amazon text, as these are copyrighted. If this is blank, the button does not appear. |
| Review link | Full link to the review on the trust website. Adding a link marks the title as a staff review. |
| Reviewed by | Name shown on the review link |
| Buy or view link | Optional link for podcasts, websites or articles |
