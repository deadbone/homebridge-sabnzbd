# Installation

## Requirements

- Check `engines` in [`package.json`](https://github.com/deadbone/homebridge-sabnzbd/blob/main/package.json) for supported Homebridge and Node.js releases. Use a Node.js release supported by your Homebridge installation.
- SABnzbd with the stable HTTP JSON API

## Homebridge UI

After npm publication:

1. Open Homebridge UI.
2. Go to **Plugins**.
3. Search for `homebridge-sabnzbd`.
4. Install the plugin.
5. Restart Homebridge.

## npm

```sh
npm install -g homebridge-sabnzbd
```

## Local Development

```sh
npm install
npm run build
npm link
```

Then add the `Sabnzbd` platform in your Homebridge configuration.

## Francais

## Prérequis

- Consultez `engines` dans [`package.json`](https://github.com/deadbone/homebridge-sabnzbd/blob/main/package.json) pour connaître les versions de Homebridge et de Node.js prises en charge. Choisissez une version de Node.js compatible avec votre installation Homebridge.
- API HTTP JSON stable de SABnzbd

## Homebridge UI

Une fois le paquet publié sur npm :

1. Ouvrez Homebridge UI.
2. Allez dans **Plugins**.
3. Recherchez `homebridge-sabnzbd`.
4. Installez le plugin.
5. Redémarrez Homebridge.

## npm

```sh
npm install -g homebridge-sabnzbd
```

## Développement Local

```sh
npm install
npm run build
npm link
```

Ajoutez ensuite la plateforme `Sabnzbd` dans la configuration Homebridge.
