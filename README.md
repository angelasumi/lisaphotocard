# lisa-photocard

A tilt-enabled holographic Lisa photocard demo.

## Run locally

Start a local static server from this folder:

```sh
python3 -m http.server 5173
```

Then open `http://localhost:5173` in Safari on the same device. For iPhone
testing from another machine, use an HTTPS URL such as GitHub Pages, Netlify, or
Vercel.

## iPhone tilt effect

On iPhone, Safari requires motion access to be requested from a user gesture.
Open the pack, tap **Enable Tilt Shine**, allow the motion permission prompt,
then tilt your phone. The photocard uses `deviceorientation` to move the
rainbow foil, glare, and 3D card rotation.

If the permission prompt does not appear, check:

- Safari Settings has **Motion & Orientation Access** enabled.
- The page is opened from `localhost` or an HTTPS URL.
- You tapped the enable button before tilting the phone.

=======
# lisaphotocard
