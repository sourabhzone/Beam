# Beam — fast device-to-device file transfer

One HTML file. Works in Safari (iPhone/iPad), Chrome (Android) and Edge/Chrome (Windows), and on Mac and Linux too.

## Put it online (2 minutes, free)
WebRTC needs HTTPS, so host `index.html` on any static HTTPS host:
- **Netlify Drop**: drag the `beam` folder onto https://app.netlify.com/drop
- **GitHub Pages**: push `index.html` to a repo → Settings → Pages
- **Cloudflare Pages / Vercel**: deploy the folder as a static site

Then open the URL on both devices. On iPhone/Android, use "Add to Home Screen" so it opens like an app.

## Using it
1. Open Beam on both devices. Each one shows a 6-character code and a QR code.
2. On the second device, scan the QR code or type the code, then tap **Connect**.
3. Drop or pick files (or paste text/links). Either side can send. Tap **Save** on received files.

## Why it's fast
- Files go **directly** between devices over an encrypted WebRTC data channel. No server stores or relays them, unless the networks block direct links (the tag next to the code shows "Relayed").
- On the same Wi-Fi, traffic stays on your local network. Speed is limited by your Wi-Fi.
- Large chunks (up to 256 KB, sized to what both browsers accept) with 8 MB flow-control buffering keep the link full. The next chunk is read from disk while the current one sends.
- The screen is kept awake during transfers (Wake Lock), so phones don't sleep halfway through.

## Good to know
- Pairing uses the free public PeerJS broker (only to exchange connection info, never file data). To run your own: `npx peerjs --port 9000`, then change `new Peer(PREFIX+myCode,{debug:0})` to
  `new Peer(PREFIX+myCode,{host:'your-host',port:443,path:'/',secure:true})`.
- Received files are held in memory until saved. Multi-GB files work on desktops; on phones, very large files (several GB) may hit browser memory limits.
- Keep both screens open while transferring. iOS pauses background tabs.
