## Abstract

This tutorial explains how to get Hot Module Replacement (HMR) working with an app created with angular-cli.

⚠️ **Note:** The `--hmr` flag [got recently added](https://github.com/angular/angular-cli/pull/3330) to angular-cli and at the time of writing it's not yet available in the version of angular-cli that is available on npmjs. To use it we need to get the latest version from GitHub, build it and configure our app to use it. 

When we have the right version of angular-cli installed we will configure our app by adding a new `environment` that has HMR enabled.

The last step is to add [the module](https://github.com/AngularClass/angular2-hmr) that actually does the HMR, and update our app to use that module, if we are in an environment that has HMR enabled.

Let's get to it! 

## Clone and build angular-cli from git

In this step we clone the latest `master` from [angular/angular-cli](https://github.com/angular/angular-cli), install it's dependencies and build it.

```shell
$ git clone https://github.com/angular/angular-cli.git
$ cd angular-cli
$ npm install
$ npm build
```

This will leave us with a `dist` directory with a few subdirectories. We need to get the full path to `dist/angular-cli`:

```shell
$ cd dist/angular-cli
$ pwd
```

The output of the last command is the path we need in one of the following steps. In my case this folder is `/Users/beeman/workspace/beeman/angular-cli/dist/angular-cli`

## Scaffold a new project

###### 💡 Related commit: [da49b58](https://github.com/beeman/angular-hmr/commit/da49b583885bb3e8aa3017660bf998c3fc1f4c1b)

In this step we will create a new project using `ng init` and configure it to use our freshly built version of angular-cli. 

⚠️ **Note:** Run the following steps in the directory where you normally save your projects. It's advised to **not** run these in the folder where we finished with the commands in the previous step.

```
$ mkdir angular-hmr
$ cd angular-hmr
$ ng init
```

The `ng init` command scaffolds our new app inside the newly created folder. It can take a while installing it's packages.

## Set angular-cli to the local version

###### 💡 Related commit: [5d82e58](https://github.com/beeman/angular-hmr/commit/5d82e589df17237b99bf1e25012a3d26beced8df)

- Open the generated project in your IDE and open the file `package.json`

- In the `devDependencies` section you'll find a reference to `"angular-cli"`.

- Update this reference so it links to the built path you saved from the first step:

    `"angular-cli": "/Users/beeman/workspace/beeman/angular-cli/dist/angular-cli",`

- Save the file and from the terminal run the following command to correctly install it:

    `$ npm install angular-cli`

- After this has been done run the `ng help` command to make sure you have the `--hmr` option available:

    `--hmr (Boolean) (Default: false) Enable hot module replacement`

## Add environment for HMR

###### 💡 Related commit: [d996c27](https://github.com/beeman/angular-hmr/commit/d996c278eda6d9bcbf5917eabfba74afa71b924d)

In this step will configure the angular-cli `environments` and define in which environment we enable HMR.

We will start out by adding and changing files in the `src/environments/` directory: 

- First we add a file called `environment.hmr.ts` with the following contents:

```typescript
export const environment = {
  production: false,
  hmr: true
};
```

- Then we edit `environment.prod.ts` and change the environment to this:

```typescript
export const environment = {
  production: true,
  hmr: false
};
```

- Lastly we edit `environment.ts` and change the environment to this:

```typescript
export const environment = {
  production: false,
  hmr: false
};
```

To enable the new environment we need to update `angular-cli.json` in the root of the project. Open the file and add the new environment like this:

```json
       "environments": {
          "source": "environments/environment.ts",
          "dev": "environments/environment.ts",
          "hmr": "environments/environment.hmr.ts",
          "prod": "environments/environment.prod.ts"
        }
```

The final thing we do in this step is update our `package.json`. Inside the `scripts` block add a shortcut to run `ng serve` with the required parameters to load HMR and the right environment:

```json
  "scripts": {
    "start": "ng serve",
    "hmr": "ng serve --hmr -e=hmr",
    "lint": "tslint \"src/**/*.ts\"",
    "test": "ng test",
    "pree2e": "webdriver-manager update",
    "e2e": "protractor"
  }
``` 

Adding this option to the scripts will allow you to start the HMR-enabled development environment by running `npm run hmr`.


## Add dependency for angular-hmr and configure app
###### 💡 Related commit: [3086908](https://github.com/beeman/angular-hmr/commit/308690837a5b225c2cf9e8a5510778a07afe50af)

Now that everything is in place to enable HMR the last thing to do is make a few changes to our app to make the magic happen.

First we install the [angular2-hmr](https://github.com/AngularClass/angular2-hmr) module as a dev-dependency:

```
$ npm install --save-dev @angularclass/hmr
```

Next we create a file called `src/hmr.ts` where configure the module: 

```typescript
import { NgModuleRef, ApplicationRef } from '@angular/core';
import { createNewHosts } from '@angularclass/hmr';

export const hmrBootstrap = (module: any, bootstrap: () => Promise<NgModuleRef<any>>) => {
  let ngModule: NgModuleRef<any>;
  module.hot.accept();
  bootstrap().then(mod => ngModule = mod);
  module.hot.dispose(() => {
    let appRef: ApplicationRef = ngModule.injector.get(ApplicationRef);
    let elements = appRef.components.map(c => c.location.nativeElement);
    let makeVisible = createNewHosts(elements);
    ngModule.destroy();
    makeVisible();
  });
};
```

The remaining thing to do is to update `src/main.ts` to use the file we just created: 

```typescript
import './polyfills.ts';

import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { enableProdMode } from '@angular/core';
import { environment } from './environments/environment';
import { AppModule } from './app/';

import { hmrBootstrap } from './hmr';

if (environment.production) {
  enableProdMode();
}

const bootstrap = () => {
  return platformBrowserDynamic().bootstrapModule(AppModule);
};

if (environment.hmr) {
  if (module[ 'hot' ]) {
    hmrBootstrap(module, bootstrap);
  } else {
    console.error('HMR is not enabled for webpack-dev-server!');
    console.log('Are you using the --hmr flag for ng serve?');
  }
} else {
  bootstrap();
}
```  

## Starting the development environment with HMR enabled:

Now that everything is set up we can run the new configuration:

```
$ npm run hmr
```

Now if you make changes to one of your components they changes should be visible automatically, without a complete browser refresh.

Try for instance updating the `title` property in `src/app/app.component.ts`, you will see the updated title appear in your browser after WebPack did it's rebuilding.

Enjoy!

# Credits

- [Justin Schwartzenberger](https://github.com/jschwarty) for adding the `--hmr` option, and explaining me how to use it.
- [AngularClass](https://github.com/AngularClass) for the [angular2-hmr](https://github.com/AngularClass/angular2-hmr) module.
- The whole Angular Community for being just plain awesome!