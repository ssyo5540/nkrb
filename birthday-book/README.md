# The Book of Us — setup guide

A one-file interactive storybook. Everything lives in `index.html`; you only ever edit
the `CONFIG` block at the very top of its `<script>` (look for the big banner that says
**"YOUR STORY LIVES HERE"**). Open `index.html` in any text editor (TextEdit works —
use *Format → Make Plain Text* first).

Every placeholder you should change is marked with `«...»` in the comments.

## 1. Add your photos

Drop photos into the `images/` folder, then point the config at them:

```js
photos: {
  scratch: "images/first-date.jpg",      // the photo hidden under the silver mist
  jigsaw:  "images/us.jpg",              // square photos look best here
  memory:  ["images/m1.jpg","images/m2.jpg","images/m3.jpg",
            "images/m4.jpg","images/m5.jpg","images/m6.jpg"]   // exactly six
}
```

- Use `.jpg` files under ~1–2 MB each so it loads fast on her phone.
- Any photo you leave as `null` shows a cute built-in placeholder, so the book
  works even before you've added a single image.

## 2. Personalize the words

In the same `CONFIG` block: `bookTitle`, `coverSub` (put her name here!), `coverDate`,
the six little `story` passages (feel free to keep them), and the `letter`
(each string is one line; `""` makes a blank line).

## 3. Set the riddle

1. Pick three emoji for a memory only she'd guess, and put them in `riddle.emojis`.
2. Encode each accepted answer so it can't be spoiled by peeking at the code:
   open `index.html` in a browser, press **F12** (or right-click → Inspect) →
   **Console**, and paste:

   ```js
   btoa("Pizza Night!".toLowerCase().replace(/[^a-z0-9]/g,""))
   ```

   Copy the quoted result (e.g. `"cGl6emFuaWdodA=="`) into the `answers` list.
   Add one entry per spelling she might try. Capitalization, spaces, and
   punctuation are ignored automatically, so "pizza night" and "Pizza-Night!"
   count as the same answer.
3. Write a `hint` she'll see if she asks for one.

## 4. Paste the gift card

Buy the Sephora eGift card, then fill in:

```js
gift: {
  amount: "$50",
  for:    "for Maya",
  code:   "6039-5312-…",   // the eGift card number from your email
  pin:    "1234",          // its PIN
  note:   "…your closing note…"
}
```

⚠️ The code and PIN sit in this file as plain text — anyone who has the file or
the link can read them by viewing the page source. Share the link only with her.

## 5. Try it

Double-click `index.html` — it runs straight from the file, no internet needed
(the fancy fonts load from Google when online, but the book still works offline).
Her progress saves automatically on her phone; the "start the story over" link on
the last page resets everything.

## 6. Put it online (Netlify Drop — free, ~1 minute)

1. Go to **https://app.netlify.com/drop** (make a free account if asked).
2. Drag the whole `birthday-book` folder onto the page.
3. It gives you a link like `https://wobbly-unicorn-123.netlify.app` —
   you can rename the site in *Site settings → Change site name* to something
   like `the-book-of-maya`.
4. Text her the link. 💌

The link is unlisted (nobody can find it unless you share it), but it is public
to anyone who has it — which is another reason to add the gift code last.
