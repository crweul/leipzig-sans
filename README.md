![Leipzig Sans: ß as the stone in a raked dry garden](images/poster.png)

# Leipzig Sans

A humanist sans serif forked from **Open Sans 3.003**, with:

- a redesigned **ß** and **ẞ** in the form of [Zürich Sans](https://github.com/crweul/zurich-sans)
- a long s, **ſ**, with the flag of f, so that f, ſ and ß are one family
- a joined **Ĳ** and **ĳ** for Dutch and Flemish
- **Bulgarian** letterforms, next to the Serbian and Macedonian ones Open Sans has
- **kerning**, as Open Sans's authors drew it but left out of their released fonts

Everything else is Open Sans, unchanged: every other glyph, the metrics, the features and the hinting. Leipzig Sans is a
variable font with weights from 300 to 800 and widths from 75 to 100, upright and italic, and also comes as 20 static
fonts.

![ß in all twenty styles: five weights, upright, italic, condensed and condensed italic](images/styles.png)

## ß, ẞ and ſ

The letters have the design of Zürich Sans, drawn in Open Sans's strokes. The small eszett is a long s whose arch runs
down a narrow neck into a round bowl; the capital rises from its stem into an arch, with a full S hanging from its right
side. The long s stands on f's stem and carries f's flag at the same height, and ß begins exactly as ſ does.

![f, ſ, ß and ẞ side by side on the lines for ascenders, capitals, x-height and baseline](images/letters.png)

![The words draußen, barfuß and GENIEẞEN in Light, ExtraBold and Regular](images/words.png)

![Goethe's Wanderers Nachtlied, set with the long s](images/poem.png)

## Ĳ and ĳ

Ĳ is a J on the baseline with an I standing on its end. ĳ is u's bowl on a j whose tail runs under the whole letter. In text
marked as Dutch or Flemish they appear by themselves where ij is typed, with accents too (*blíj́f*), but not in words like *Beijing*
or *minijurk*, where i and j are two letters.

![The word IJsvrij, set with Ĳ and ĳ](images/dutch.png)

## Bulgarian

Bulgarian text gets the letterforms used in Bulgaria. In programs without a language setting, turn on the stylistic set `ss07`,
"Bulgarian forms".

![The word дъжд in the Bulgarian letterforms](images/bulgarian.png)

On the web, the page's language chooses them: `<html lang="nl">` or `<html lang="bg">`.

## Character set

1,010 characters: Latin, extended Latin, Greek, Cyrillic and Hebrew, figures and symbols.

![The Leipzig Sans character set](images/charset.png)

## Use

- [`fonts/variable`](fonts/variable): the variable fonts, for the desktop
- [`fonts/ttf`](fonts/ttf): the static fonts, for programs without variable fonts
- [`fonts/webfonts`](fonts/webfonts): the variable fonts as WOFF2

Install either the variable or the static fonts, not both.

```css
@font-face {
  font-family: "Leipzig Sans";
  src: url("LeipzigSans[wdth,wght].woff2") format("woff2");
  font-weight: 300 800;
  font-stretch: 75% 100%;
  font-style: normal;
}
@font-face {
  font-family: "Leipzig Sans";
  src: url("LeipzigSans-Italic[wdth,wght].woff2") format("woff2");
  font-weight: 300 800;
  font-stretch: 75% 100%;
  font-style: italic;
}
```

## License

[SIL Open Font License 1.1](LICENSE), with Reserved Font Name "Leipzig Sans". The fonts are free to use, including on
websites and in apps. Modified versions must stay under the same license and may not use the name Leipzig Sans.

Based on [Open Sans](https://github.com/googlefonts/opensans) by The Open Sans Project Authors. Open Sans is a trademark
of Google; Leipzig Sans is not connected with Google.
