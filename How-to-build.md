# Build instructions

In the main directory run:

`npm version patch` // or another version increment - for the dev script

`npm run build`

`cp README.md dist/README.md`

`cd dist`

`npm version patch` // or another version increment - for the prod script

Now to publish or link the library, use:

`npm publish`

or

`npm link`