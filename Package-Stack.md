# Summary 
This includes a list of all the packages as well as commands for adding them to project using Yarn.

# Package List
- **Prod**
  - `react` : Needed for implementing the `examples` of how to use this package
  - `react-dom` : Same reason as `react`
- **Dev**
  - `autoprefixer` : Sames as `react`, but specifically for CSS Browser Vendor Prefixes
  - `babel-core` : 
  - `babel-loader` : 
  - `babel-plugin-transform-runtime` : 
  - `babel-preset-es2015` : 
  - `babel-preset-react` : 
  - `bootstrap-loader` : 
  - `bootstrap-sass` : 
  - `css-loader` :
  - `file-loader` :
  - `jest` : Used for assertion and snapshot testing 
  - `jquery` : 
  - `node-sass` : 
  - `postcss-loader` :
  - `resolve-url-loader` : 
  - `sass-loader` : 
  - `style-loader` : 
  - `svg-sprite-loader` : 
  - `url-loader` : 
  - `webpack` : 
  - `webpack-browsersync` :
  - `webpack-dev-middleware` :
  - `webpack-hot-middleware` : 


- **Global**
  - `firebase-tools` : Needed for deploying examples to firebase hosting.
  - `webpack-dev-server` : Needed for being able to utilize hot reloading, etc... during development
  - `jest` : For some reason the local package install doesn't work on it's own 😠 ! Need to do run `jest` globally instead of `npm test`.
# Add Dependencies Commands
- **Add Prod Dependencies**

`yarn add react react-dom`

- **Add Dev Dependencies**

`yarn add --dev autoprefixer babel-core  babel-loader  babel-plugin-transform-runtime babel-preset-es2015  babel-preset-react  bootstrap-loader  bootstrap-sass  css-loader file-loader  jest  jquery  node-sass  postcss-loader resolve-url-loader  sass-loader  style-loader  svg-sprite-loader  url-loader  webpack  webpack-browsersync webpack-dev-middleware webpack-hot-middleware`

- **Install Global Dependencies**

`yarn global add firebase-tools jest webpack-dev-server`