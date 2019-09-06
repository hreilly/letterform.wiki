Welcome to the letterform wiki!

This project is a designed to eventually offer a comprehensive overview of the "why" behind progressive email design. It includes boilerplate pieces, CSS classes, FAQs, guidelines, modules, and tutorials. 

Please note, this project is still in progress. You're more than welcome to use it as you wish, and the boilerplate is in a stable form. From this point forward, I'll continue to add progressive enhancements and template pieces as I can.

## Quick Reference

### Images 

Always size your images to the largest you want them to possibly display. This is because certain email clients will always render `width:100%` images at their native resolution, regardless of container size. The main takeaway here is that full-width images should never be natively larger than your center column; otherwise, they will blow out the layout.

### Inlining

Your work will be much less time-consuming if you write CSS and use a service to pull all of your clean styles inline. This is especially important for client fixes, as they often need to be applied to every single element. Do you really want to add `mso-table-lspace: 0pt !important` to every single tag? 

### Padding & Margins

There is good support for both pixel and percentage based negative spaces, but watch out for which block level is being used in the calculation. For best results, apply padding and margin to `<tr>` or `<td>` elements, as some clients will forcibly style `<p>` and `<h#>` tags, even when you use preventative measures. However, you can also play with line-height for more flexibility in your layout designs. One of my favorite fool-proof spacer tricks is `<p style="line-height: 20px>&nbsp;</p>`, where you can set to the line height to your liking. This works especially well with consecutive or nested tables.

### Typography

A good font stack is the most essential part of your email typography. Even if it's as simple as `font-family: Arial, 'sans-serif'`, you're maintaining a consistent look and managing what your readers receive. You'll find instructions in the repo for utilizing web fonts for more creativity. For help building a nice fallback stack of common "web safe" system fonts, check out [cssfontstack.com](https://www.cssfontstack.com/).
