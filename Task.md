* Install devDependencies
  - `npm install --save-dev`
  - `npm install --production --save-dev`
  - `npm update --production --save-dev`
* Uninstall devDependencies
  - `npm uninstall <?> --save-dev`
  - `npm uninstall download --save-dev`
* Check for outdated
  - `npm outdated`
  - `npm update --save-dev`
* Download development library
  - `npm run download`
  - `npm run download -- --pro=<?>`
* Gulp (sass, js)
  - `gulp`
  - `gulp --pro=<?>`
* Build for production
  - `npm run build -- --os=<ios|android|web|electron|chrome> --pro=<?>  --dir=<?>`
    - `npm run ios`
    - `npm run android`
    - `npm run web`
    - `npm run electron`
    - `npm run chrome`
    - `npm run docs`
    - `npm run developer`