# tracyegbas.com

Static site: one `index.html`, no build step. Upload this folder to any static host (Netlify, Vercel, GitHub Pages, Cloudflare Pages) and point tracyegbas.com at it.

**Adding the portrait:** put the photo in the `images` folder as `images/tracy.jpg`, then in `index.html` replace the `<span>Portrait</span>` inside `<figure class="portrait">` with the line below, and remove `padding:14px` from the `.portrait` rule:

    <img src="images/tracy.jpg" alt="Portrait of Tracy Egbas">
