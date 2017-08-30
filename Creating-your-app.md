# Creating your app #

## Using nw-app-example as starting point ##

> You can download archive with all the changes from this page applied to nw-app-example [here](https://gist.github.com/jazziebgd/8b07f06bc6ef9057a590fbdcd002f905/raw/my-app.zip "my-app example") - just run `npm install` and `nwjs .` or `nw.exe .` depending on your platform.

You can use example app from [nw-app-example](https://github.com/nwfw/nw-app-example) repository as your starting point. In order to clean example app code and get clean slate for your app, you should do the following:

* Clone [nw-app-example](https://github.com/nwfw/nw-app-example) repository.
* Remove `nw-canvas-playground` and `nw-app-test` module dependencies from `package.json` file
* Execute `npm install`
* Configuration changes
  * Set `appConfig.componentModules` configuration variable from `config.js` file to empty object: `componentModules: {}`
  * Remove entire menu item with label 'Main view' (and one of the separators that surround it) from `appConfig.menuData.menus` in configuration file.
* File changes
  * Delete `./app/components/modal` directory
  * Delete `./app/components/app/app-main` directory
  * Copy `./node_modules/nw-skeleton/app-wrapper/components/app/app-main` directory to your `./app/components/app` directory

Voilà - you have empty application with default `app-main` view copied to your local app. You can start it by executing `nwjs .` (Mac/Linux) or `nw.exe .` (Windows).

### Setting up components and component relations ###

#### Component directories ####

Components are loaded automatically upon system start. Locations from which components are loaded are configured via `appConfig.componentDirectories` variable. It has three sub-values for three component types (more info on that [here](https://github.com/nwfw/nw-app-example#components "nw-skeleton components"):

```javascript
  componentDirectories: {
    component: ['./app/components/app/'],
    globalComponent: ['./app/components/global/', './app/components/form'],
    modalComponent: ['./app/components/modal/']
  }
```

These values should already be present in `config.js` file. Please note that these values are extending system component directories under `wrapper.componentDirectories` config variable in `./node_modules/nw-skeleton/config/appWrapperConfig.js` file.

Order for component directories is derived from array members themselves, so if you need to override app / system components with components from your directory, add that directory to the end of the corresponding array in `config.js` file.

#### Component mapping ####

Mapping of parent-children relations is done via `appConfig.componentMapping` configuration variable. You can refer to `wrapper.componentMapping` config variable in `./node_modules/nw-skeleton/config/appWrapperConfig.js` file for details on component mapping format.

Let's say that you want to create component 'my-main' that will be used as 'app-main' child. You should do the following:

* Create component directory `./app/components/app/my-main` and create these files:
  * 'my-main.html'
  * 'my-main.js'
  * 'my-main.css'
  * 'componentState.js'

* Paste following code into 'my-main.html':

```html
    <div class="my-main">
        This is my-main component!
    </div>
```

* Paste following code into 'my-main.js':

```javascript
exports.component = {
    name: 'my-main',
    template: '',
    props: [],
    data: function () {
        return appState.mainData;
    },
    methods: {},
    watch: {},
    computed: {
        appState: function(){
            return appState;
        }
    },
    components: {}
};
```

* Paste following code into 'my-main.css':

```css
.my-main {
    padding: 10px;
    color: #FF0000;
    text-align: center;
}
```

* Paste following code into 'componentState.js':

```javascript
  exports.appState = {};
```

* Map your component under 'app-window' > 'app-main' by setting configuration variable `appConfig.componentMapping` in `config.js` file to the following value:

    ```javascript
    componentMapping: {
        'app-window' : {
            name: 'app-window',
            components: {
                'app-main': {
                    name: 'app-main',
                    components: {
                        'my-main': {
                            name: 'my-main'
                        }
                    }
                }
            }
        }
    }
    ```

* Restart (or, if debug is enabled, reload the app with Cmd-R on Mac or Ctrl-R on Windows/Linux)

You should see text 'This is my-main component!' from your component in red color.

<div align="center">

  ![My-main component](https://gist.githubusercontent.com/jazziebgd/8b07f06bc6ef9057a590fbdcd002f905/raw/my-main-component.png "My-main component")

</div>

The system automatically recognized .css and .html files with same name as the component and used them as stylesheet and template respectively.

#### Component configuration ####

Each component from `componentMapping` config variable needs only `name` property which is required. Beside it, there can be other properties that configure that component:

* `components` - Object that contains data on children components
* `dataName` - String name (path) to property that contains component data, i.e. 'appState.myMainData'
* `data` - Object that represents this component data
  * _If both `dataName` and `data` are present, `data` has precedence._
  * _If neither `dataName` nor `data` are present, `data` property from component js file is used as component data._
* `componentCssFiles` - An array of file paths for css files that should be loaded with the component. If omitted, system tries to load \[COMPONENT_NAME\].css file automatically.

So, our fully-configured 'my-main' component might look something like this:

```javascript
    'my-main': {
        name: 'my-main',
        components: {},
        dataName: 'appState.appData.myMainData',
        data: {
            title: 'My-main title'
        },
        componentCssFiles: ['css-one.css', 'css-two.css']
    }
```

In addition to `appConfig.componentMapping` configuration variable, you can also use `componentState.js` file to set all the data in the `appState` variable that you need. Let's look at example component state file:

```javascript
    exports.appState = {
        appData: {
            myMainData: {
                title: 'My-main title',
                text: 'My-main text'
            }
        },
        config: {
            appInfo: {
                name: 'Override app name',
            }
        }
    };
```

Here, we set `appState.appData.myMainData` variable that component (or the app itself) can use, as well as override `config.appInfo.name` variable. Although it is possible to override all data from `componentState.js` file, it is not recommended, since multiple components can make a mess of the `appState.config` object and some of config variables can end up saved in localStorage and persist, creating problems further in the development.

So, that's it! You can create more components, map them as you wish and develop your app easily. 

> You can download archive with all the changes from this page applied to nw-app-example [here](https://gist.github.com/jazziebgd/8b07f06bc6ef9057a590fbdcd002f905/raw/my-app.zip "my-app example") - just run `npm install` and `nwjs .` or `nw.exe .` depending on your platform.