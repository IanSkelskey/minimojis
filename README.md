<p align="center">
  <img src="banner.gif" alt="Minimojis — 83 pixel art emojis, 16×16, by Ian Skelskey">
</p>

# Minimojis — Free Samples

Eight free emojis from **[Minimojis](https://ianskelskey.itch.io/minimojis)**, a pack of 83
pixel-art emoticons drawn on a 16×16 canvas. They're hosted here so you can drop them straight
into GitHub comments, issues, pull requests and READMEs, and into comments on itch.io. Please
do — I'd love to see them turn up on other people's pages.

<p align="center">
  <img src="64x64/crying_face.png" width="32" alt="crying_face">&nbsp;
  <img src="64x64/enraged_face.png" width="32" alt="enraged_face">&nbsp;
  <img src="64x64/tears_of_joy.png" width="32" alt="tears_of_joy">&nbsp;
  <img src="64x64/alien.png" width="32" alt="alien">&nbsp;
  <img src="64x64/heart_eyes.png" width="32" alt="heart_eyes">&nbsp;
  <img src="64x64/stoned_face.png" width="32" alt="stoned_face">&nbsp;
  <img src="64x64/cold_face.png" width="32" alt="cold_face">&nbsp;
  <img src="64x64/pile_of_poo.png" width="32" alt="pile_of_poo">
</p>

## Using them

### On GitHub

Paste this into any comment, swapping in the name of the emoji you want:

```html
<img src="https://raw.githubusercontent.com/ianskelskey/minimojis/main/64x64/heart_eyes.png" width="32">
```

That gives you a 32px emoji that stays crisp. For one that sits inline with your text, use the
32×32 file at half size instead:

```html
<img src="https://raw.githubusercontent.com/ianskelskey/minimojis/main/32x32/heart_eyes.png" width="16">
```

### On itch.io

itch.io comments take Markdown images, and the emoji shows at the file's own size, so pick
the folder for the size you want. `32x32/` sits nicely in a line of text:

```markdown
![heart_eyes](https://raw.githubusercontent.com/ianskelskey/minimojis/main/32x32/heart_eyes.png)
```

Use `64x64/` for a bigger reaction, or `16x16/` for the original size.

### The emojis

| | Name | | Name |
|:-:|---|:-:|---|
| <img src="64x64/crying_face.png" width="32"> | `crying_face` | <img src="64x64/heart_eyes.png" width="32"> | `heart_eyes` |
| <img src="64x64/enraged_face.png" width="32"> | `enraged_face` | <img src="64x64/stoned_face.png" width="32"> | `stoned_face` |
| <img src="64x64/tears_of_joy.png" width="32"> | `tears_of_joy` | <img src="64x64/cold_face.png" width="32"> | `cold_face` |
| <img src="64x64/alien.png" width="32"> | `alien` | <img src="64x64/pile_of_poo.png" width="32"> | `pile_of_poo` |

### Why the sizes?

GitHub strips CSS from comments, so there's no way to tell the browser to keep pixel art sharp.
Any image shown at a size other than its own gets smoothed and goes blurry. Every emoji here
comes pre-scaled, nearest-neighbor, in three sizes:

- **16x16/** — the original
- **32x32/** — 2×, shown at `width="16"` for inline use
- **64x64/** — 4×, shown at `width="32"` for reactions

Showing each file at exactly half its size keeps it crisp on both standard and high-DPI screens.

## Want all 83?

The full pack has 75 more, including the happy ones, the deadpan ones, a few homages, a
Halloween set, food, hearts and symbols, plus a spritesheet and enlarged copies up to 128×128.

**[Get Minimojis on itch.io →](https://ianskelskey.itch.io/minimojis)**

I'd like to see the pack grow past 100. If there's an emoji you'd use that isn't in it yet,
[open an issue](https://github.com/ianskelskey/minimojis/issues) or leave a comment on the itch page.

## License

The eight samples in this repo are free to use in GitHub and itch.io comments, issues,
READMEs, and personal and commercial projects. Credit is appreciated: **Minimojis by Ian Skelskey**.

Please don't redistribute them as an asset pack or emoji set of your own.

Hand-drawn, no AI.
