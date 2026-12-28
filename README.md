# toffy-oatpp-web-ui

This is a Vue 3 project built with Vite and Vuetify. The project is part of the `toffy-oatpp` project. To properly retrieve and display the data, the `toffy-oatpp` project needs to be built and run. The `toffy-oatpp-web-ui` project displays a list of real-time images and settings retrieved from the `toffy-oatpp` API and provides functionality to view details and images. The user interface includes vertically listed cards for each real-time image and setting, and buttons for detailed views and image displays.

![toffy-oatpp-web-ui_2](https://github.com/user-attachments/assets/097b4099-1153-46a6-8099-780ab0368014)

## Project Structure

- **Vue 3**
- **Vite** (Development environment)
- **Vuetify 3** (UI framework)

## Features

- Fetches real-time image and settings from an API.
- Displays each real-time image and settings in a vertically listed card format.
- Error handling for failed API calls.

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Type-Check, Compile and Minify for Production

```sh
npm run build
```

## API

The HTTP contract this app assumes from the `toffy-oatpp` backend — endpoints,
payload shapes, streaming semantics, error behaviour, and the places where the
client and the server disagree — is documented in [docs/API.md](docs/API.md).

## Dependencies

`npm update` brings the declared ranges up to date. TypeScript stays pinned at
`~5.9`: `vue-tsc` 3.x `require.resolve`s a `typescript/` subpath that TypeScript
7 no longer exports (`ERR_PACKAGE_PATH_NOT_EXPORTED`), so TS 7 breaks
`npm run type-check`. Vuetify 4, vue-router 5 and ky 2 are upgraded with
`vue-tsc` type-check and `vite build` green; this repo has no browser test, so
runtime behaviour under those majors is unverified here.
