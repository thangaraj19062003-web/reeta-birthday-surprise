# For Reeta — Birthday Surprise

A mobile-first, cinematic birthday surprise website made by Thangaraj for Reeta.

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Production build

```bash
npm run build
npm run preview
```

## Deploy to Vercel

Import this folder as a Vercel project. Framework preset: **Vite**. Build command: `npm run build`. Output directory: `dist`.

## Personalize

All main content is in `src/main.jsx` inside the `CONFIG` object:
- `girlfriendName`, `senderName`, `birthdayDate`, `pin`
- `heroMessage`, `letter`, `appreciation`, `memories`, `gallery`

Replace images in `public/images/` and keep the filenames, or update the image paths in `CONFIG`. The included pictures are AI-generated illustrative visuals, not real photographs of you or Reeta. Replace them with your own photos for a truly personal version. Photos are not blurred by the site.

The PIN screen is a personal surprise gate only; the PIN is stored in client-side JavaScript and is not real security. Do not use it to protect confidential content.

## Optional audio

The music control is currently a visual demo and does not play an audio file. To add music, place an audio file in `public/audio/` and wire an HTMLAudioElement into the player state in `src/main.jsx`. Playback should remain user-initiated.

## Privacy

The page includes `noindex,nofollow` and no analytics. A public Vercel URL is still accessible to anyone who has the link; the client-side PIN is not access control.
