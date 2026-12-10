# Show SidewalkPerson image in the footer

The image is only referenced by `author.avatar`, which no page displays.

1. Remove `author.avatar` from `_config.yml`.
2. Add the image to `_includes/footer/custom.html`.
3. Size it in `assets/css/main.scss` (small, rounded, to the left of the footer text).
4. Verify with `bundle exec jekyll build` and a local preview.
5. Link the image to the site root.
6. Vertically center the footer text against the image with CSS grid.
