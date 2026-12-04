# Good Questions

## Play now

Unzip the folder and open **index.html** in a web browser. Pick Friends, Funny, Relationship, or Spicy. Use **Next card** to draw or **Skip** to pass. The game shuffles within each level, moves to the next level after that, and draws each card once per round.

On a supported phone browser, open your hosted HTTPS link, pick a deck, and tap **Enable shake**. If the phone asks for motion access, allow it to draw a card with a shake. The on-screen buttons work without motion access.

The sliders icon on the home screen opens **Customize**. Choose a swatch, enter a hex like `#C096F6`, or pick a background image. Your theme stays in that browser, so everyone can use the same link with their own look. The game runs without an account.

## Edit the questions

1. Open **Good-Questions-Cards.xlsx** and edit the **Cards** tab. Keep the first row as **Deck**, **Level**, **Question**. Add or delete question rows as needed and keep at least one card in each deck.
2. Use the existing level names. **Friends** and **Relationship** use Easy, Getting deeper, and Vulnerable. **Funny** uses Easy, Absurd, and Chaos. **Spicy** uses Flirty, Bold confession, and Intimate.
3. Save the workbook as **.xlsx**. Open the game in a current browser, choose **Edit questions → Import Excel file**, and select that workbook. You can immediately play the imported deck in the open tab.
4. Select **Download updated HTML** to make the edits permanent. Keep the new file as **index.html**. To update the same shared URL and NFC tag, replace your hosted **index.html** with the new one.

## Share the game and set up the NFC tag

1. Make a **separate** GitHub repository for this game so your kitchen list keeps its own link. Upload **index.html** at the root of the game repo. All the art, type, and cards are inside it.
2. In the repo, go to **Settings → Pages**. Set **Source** to **Deploy from a branch**. Choose the branch with your HTML (typically **main**) and **/(root)**, then save. Once Pages shows the HTTPS address, test it on your phone and share that address. [GitHub Pages guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
3. In the NFC writing app you used for your kitchen list, create a **URL** record using the same HTTPS address. Write it to your new tag and test the tag with a phone. Later question edits can go to the same URL.
