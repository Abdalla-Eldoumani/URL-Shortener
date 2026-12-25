# URL Shortener

A Chrome extension I made in September 2023. You right-click a page and choose Shorten URL, and [Bitly](https://bitly.com) makes a short link for it. Clicking the extension's icon shows you the link.

It needs your own Bitly access token, which goes on line 2 of `background.js`, where it says `YOUR_BITLY_API_TOKEN`. Then open `chrome://extensions`, turn on Developer mode, press Load unpacked and pick this folder.

Look at the link soon after you make it. The extension only keeps it in memory, and Chrome clears that once the extension has been idle for 30 seconds. After that it says "Error generating URL.", which is also what it says before you've shortened anything.
