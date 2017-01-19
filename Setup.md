
```
# ssh to target host ...

# install from git
git clone https://github.com/ohsu-computational-biology/euler.git
cd euler 
git submodule init
git submodule update

# update docker and docker compose
sudo apt-get upgrade docker-engine
sudo curl -L "https://github.com/docker/compose/releases/download/1.9.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose

# set kernel param for elastic
sudo sysctl -w vm.max_map_count=262144

# setup useful aliases ... (see euler/README) 

# setup .env file 
# ... (see euler README)


# start all
docker-compose -f docker-compose.yml -f docker-compose-development.yml -f docker-compose-openstack.yml -f docker-compose-dcc.yml up

# setup users in keystone
# exec keystone ... (see euler/services/keystone README)

# run tests
# exec api ... (see euler/services/api README)

```

### FYI.  these steps have been automated.
see https://github.com/ohsu-computational-biology/euler/pull/10

```


# prepare node app for environment
cd services/dcc-portal
# setup branding
cp CUSTOM_PATHS.js.example CUSTOM_PATHS.js
cp CUSTOM_BRANDING.js.example CUSTOM_BRANDING.js
# patch webpack
+++ b/dcc-portal-ui/config/webpack.config.prod.js
@@ -3,8 +3,8 @@ var webpack = require('webpack');
 var HtmlWebpackPlugin = require('html-webpack-plugin');
 var ExtractTextPlugin = require('extract-text-webpack-plugin');
 var CopyWebpackPlugin = require('copy-webpack-plugin');
-var paths = require('./ICGC_PATHS');
-// var paths = require('./CUSTOM_PATHS');
+//var paths = require('./ICGC_PATHS');
+var paths = require('./CUSTOM_PATHS');

 module.exports = {
   bail: true,
@@ -63,8 +63,8 @@ module.exports = {
             },
             {
               search: '\<branding-settings\>\<\/branding-settings\>',
-              replace: `<script>window.$ICGC_BRANDING = ${JSON.stringify(require('./ICGC_BRANDING.js'))}</script>`
-//              replace: `<script>window.$ICGC_BRANDING = ${JSON.stringify(require('./CUSTOM_BRANDING.js'))}</script>`
+//              replace: `<script>window.$ICGC_BRANDING = ${JSON.stringify(require('./ICGC_BRANDING.js'))}</script>`
+              replace: `<script>window.$ICGC_BRANDING = ${JSON.stringify(require('./CUSTOM_BRANDING.js'))}</script>`
             }
           ]
         }


```

### automated
Jan-18 additional setup needed for certs
```
PORT=443 API_SOURCE=http://ip.or.url.to.api.server:port  npm start

+++ b/dcc-portal-ui/tasks/start.js
@@ -13,6 +13,7 @@ var detect = require('./utils/detectPort');
 var prompt = require('./utils/prompt');
 // var config = require('../config/webpack.config.dev');
 var config = require('../config/webpack.config.prod');
+var fs = require('fs');

 // Tools like Cloud9 rely on this
 var DEFAULT_PORT = process.env.PORT || 9000;
@@ -174,6 +175,10 @@ function runDevServer(port) {
         secure: false,
       },
     },
+    https: {
+      key: fs.readFileSync('../../../compbio-tls/wild.compbio.ohsu.edu.key'),
+      cert: fs.readFileSync('../../../compbio-tls/compbio_ohsu_edu_cert.cer'),
+    }
   }).listen(port, (err, result) => {
     if (err) {
       return console.log(err);
```

