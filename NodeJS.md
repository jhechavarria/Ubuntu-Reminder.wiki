## Force NodeJS update

Current available version through the Aptitude package manageris 6.X. If you wish to update to NideJS latest version type these three commands.

```
sudo npm cache clean -f
sudo npm install -g n
sudo n stable
```

source: https://askubuntu.com/questions/426750/how-can-i-update-my-nodejs-to-the-latest-version

## Keep server alive

NodeJS defaultbehaviour forces you to restart manually your server after any change made within the code to reload everything and run. The Nodemon module helps to keep your server alive by watching your files and restarting automatically on ant made change.

```
sudo npm i -g nodemon
```

Start any server with `nodemon your_page.js` and it will be kept running.

source: https://www.npmjs.com/package/nodemon

## Dockerfile errors

When calling `npm install` in Dockerfiles, you can have these errors.

```
npm WARN optional Skipping failed optional dependency /nodemon/chokidar/fsevents:
npm WARN notsup Not compatible with your operating system or architecture: fsevents@1.2.7
```

To solve them, add the `--no-optional` flag to install commands

source: https://stackoverflow.com/questions/40027688/failed-optional-dependency-chokidar-fsevents

## Use NPM without `sudo`

Once ~/.npm directory exists, execute:

```
sudo chown -R $(whoami) ~/.npm
```

source: https://stackoverflow.com/questions/16151018/npm-throws-error-without-sudo

## Discord.js

### Track any reaction

source: https://github.com/AnIdiotsGuide/discordjs-bot-guide/blob/master/coding-guides/raw-events.md