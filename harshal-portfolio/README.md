# Harshal Joshi — Portfolio

Single-file portfolio (HTML + CSS + JS, photo embedded). No build step.

## Run
Open `index.html` in any browser.

## Edit
- Text, projects, contact details: edit `index.html`.
- Robotic intro: edit `assets/robotic-intro.html`; it plays once on page load and is skipped for reduced-motion settings.
- Portrait rotation: the hero image makes one 3D turn over the page's full scroll range; reduced-motion settings disable the effect.
- Phone/email/LinkedIn/GitHub in the Contact section are from the resume — update them if they are placeholders.
- Chatbot icon: replace `assets/chatbot-icon.png` to change the chat button illustration.
- Photo: embedded as base64 in the `<img>` inside `.ph`. To use a file instead, set
  `src="assets/harshal-cutout-chest.png"` (or the full-body one).

## Deploy (free)
Upload the folder to Netlify Drop, Vercel, or GitHub Pages.
