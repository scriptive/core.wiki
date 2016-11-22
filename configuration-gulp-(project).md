```javascript
  "gulp":{
    "sass":{
      "debugInfo": true,
      "lineNumbers": false,
      "errLogToConsole": true,
      "outputStyle": "compressed"
    },
    "js":{
      "output":{
        "beautify": true, 
        "comments":"license"
      },
      "compress":true,
      "preserveComments":"license"
    },
    "custom":{
      "script": {
        "source":"tmp.delete/src/*.js",
        "target":"tmp.delete/des",
        "pipe":{
          "gulp-include":{},
          "gulp-uglify":{
            "mangle":false,
            "output":{
              "beautify": false, 
              "comments":"license"
            },
            "compress":true,
            "preserveComments":"license"
          }
        }
      },
      "style": {
        "source":"tmp.delete/src/*([^A-Z0-9-]).scss",
        "target":"tmp.delete/des",
        "pipe":{
          "gulp-sass":{
            "style": "compressed"
          }
        }
      }
    }
  }
```