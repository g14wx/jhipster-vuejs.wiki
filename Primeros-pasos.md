# Install Vuetify Jhipster

primero tenemos que instalar todas las dependencies del proyecto:

    npm install vuetify vuetify-loader@1.4.3 node-sass sass-loader fibers

vuetify loader saltará el siguiente error, si no especificamos correctamente la versión 1.4.3:

> Compile _error_ [_VueLoaderPlugin Error_] _vue_-_loader 15 currently
> does not support vue rules with oneOf_

así que desinstalamos el vuetify loade, r si es que no se instaló la versión que necesitamos:

     npm uninstall vuetify-loader

así que instalamos de nuevo:

    npm install vuetify-loader@1.4.3 -D
   
  Webpack en jhipster presenta 3 archivos de configuracion.

 1. Webpack.common.js 
 2. Webpack.dev.js 
 3. Webpack.prod.js

El que comparten los archivos dev.js y prod.js es el archivo webpack.common.js, así que seguimos las instrucciones de vuetify, agregamos *VuetifyLoaderPlugin*, al archivo webpack.common.js.

**Webpack.common.js** 

```js
// vue.config.js

const VuetifyLoaderPlugin = require('vuetify-loader/lib/plugin')

module.exports = {
  configureWebpack: {
    plugins: [
      new VuetifyLoaderPlugin({
        /**
         * This function will be called for every tag used in each vue component
         * It should return an array, the first element will be inserted into the
         * components array, the second should be a corresponding import
         *
         * originalTag - the tag as it was originally used in the template
         * kebabTag    - the tag normalized to kebab-case
         * camelTag    - the tag normalized to PascalCase
         * path        - a relative path to the current .vue file
         * component   - a parsed representation of the current component
         */
        match (originalTag, { kebabTag, camelTag, path, component }) {
          if (kebabTag.startsWith('core-')) {
            return [
              camelTag,
              `import ${camelTag} from '@/components/core/${camelTag.substring(4)}.vue'`
            ]
          }
        }
      })
    ],
  },
}

```
Este es para un Custom dynamic import [Treeshaking](https://vuetifyjs.com/en/features/treeshaking/#custom-dynamic-imports)

Ahora nos queda agregar el sass-loader tanto al archivo webpack.dev.js y webpack.prod.js 

**webpack.dev.js**  y **webpack.dev.js** 

```js

module.exports = {
  module: {
    rules: [
      {
        test: /\.s(c|a)ss$/,
        use: [
          'vue-style-loader',
          'css-loader',
          {
            loader:  'sass-loader',
            // Requires sass-loader@^7.0.0
            // options: {
            // implementation: require('sass'),
            // fiber: require('fibers'),
            // indentedSyntax: true // optional
            // },
            // Requires sass-loader@^8.0.0
            options:  {
              implementation:  require('sass'),
              sassOptions:  {
                fiber:  require('fibers'),
                //comment the next line
                // indentedSyntax: false // optional
              },
            },
          },
        ],
      },
    ]
  }
}
```

ahora bien saltara un error si no indicamos una regla mas:
# [Error: “You may need an additional loader to handle the result of these loaders.”](https://stackoverflow.com/questions/62738146/error-you-may-need-an-additional-loader-to-handle-the-result-of-these-loaders)

en ese caso agregamos una regla mas:
```js
{

test: /\.css$/,

	use:[
      {
        test: /\.s(c|a)ss$/,
        use: [
          'vue-style-loader',
          'css-loader',
          {
            loader:  'sass-loader',
            // Requires sass-loader@^7.0.0
            // options: {
            // implementation: require('sass'),
            // fiber: require('fibers'),
            // indentedSyntax: true // optional
            // },
            // Requires sass-loader@^8.0.0
            options:  {
              implementation:  require('sass'),
              sassOptions:  {
                fiber:  require('fibers'),
                //comment the next line
                // indentedSyntax: false // optional
              },
            },
          },
        ],
      },
      {
        test: /\.css$/,
        use: [
          'vue-style-loader',
          'css-loader',
        ]
      },

    ]//utils.styleLoaders({ sourceMap: config.dev.cssSourceMap, usePostCSS: true }),

},

```

debemos de comentar la linea :

```js
utils.styleLoaders({ sourceMap: config.dev.cssSourceMap, usePostCSS: true }),
```

debido a que esta es la que no permite a sass-loader tener acceso, para hacer una "compilación"

Ahora tenemos que crear un archivo "plugin" para poder agregar vuetify al proyecto yo cree un nuevo directorio bajo src/main/webapp/app/plugins

```js
import Vue from 'vue';
import Vuetify from 'vuetify/lib';

Vue.use(Vuetify);

const opts = {};

export default new Vuetify(opts);

```
ahora solo importamos vuetify a el archivo main.ts
```js
import vuetify from '@/plugins/vuetify'; // path to vuetify export
......
new Vue({
  el: '#app',
  ......
  vuetify,
});

```

Para agregar los iconos MDI [agregar iconos MDI](https://stackoverflow.com/questions/57053728/vuetify-icon-not-showing)

instala el paquete 

```
npm install @mdi/font --save
```

luego importas la siguiente linea al archivo src/main/webapp/app/plugins/vuetify.js

*vuetify.js*

```js
import '@mdi/font/css/materialdesignicons.css'
```

quedando asi:

```js
import Vue from  'vue';

import Vuetify from  'vuetify/lib';

  

Vue.use(Vuetify);

import  '@mdi/font/css/materialdesignicons.css';

const  opts  =  {};

  

export  default  new  Vuetify(opts);

ya con esto sera posible agregar vuetify a tu proyecto
