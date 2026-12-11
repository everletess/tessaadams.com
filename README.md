# tessaadams.com

One static page. No build step. Hosted on Netlify, deployed from this repo.

- `index.html`: the page. Forms use Netlify Forms (`data-netlify="true"`).
- Add a weekly explainer: copy one `<li>` in the `qa` list and change the number, question and answer.
- Show reels: paste reel links into the `data-ig=""` slots in the Instagram section.
- `img/`: photos. `thanks.html`: fallback after a form is sent.

Forms: Netlify Forms, detection enabled. Submissions appear under Forms in the Netlify project "tessaadamscom".

## Weekly updates
- New explainer: in index.html, copy one `<li>` in the `<ol class="qa">` list, paste it above the "New one every week" line, bump the number.
- Reels: paste a reel or post link into a `data-ig=""` slot in the Instagram section. Empty slots stay hidden.
