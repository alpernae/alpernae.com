# Publishing blog translations

The site uses Hugo's Markdown language variants. English posts keep the usual name,
for example `content/blog/my-post.md`. Put the Turkish version beside it as
`content/blog/my-post.tr.md`. Matching base names connect the two pages.

Add `show_translations: true` to the front matter of **both** files to show the
EN/TR links on the article. The links open the same post in the selected language:
English stays at `/blog/my-post/`, and Turkish opens at `/tr/blog/my-post/`.
Set it to `false` or remove it to hide the switch.

Use Hugo's `draft: true` in a translation's front matter to hold that language
back from publication. Remove it or set it to `false` when ready to release.
Only enable the switch when both translations are published.
