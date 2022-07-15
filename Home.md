# vue-store-oidc documentation

The library is available as an [npm package](https://www.npmjs.com/package/vue-store-oidc). oidc-client-ts is a peer dependency.
To install the package (and it's peer dependency) run:

```bash
npm install oidc-client-ts vue-store-oidc --save
```

For reference, there is [an example](https://github.com/elvodora/vue-store-oidc-example) of a working implementation.

## How to implement vue-store-oidc

### 1) Create your oidc settings

```js
// https://github.com/elvodora/vue-store-oidc-example/blob/master/src/config/oidc.ts

export const oidcSettings = {
  authority: 'https://your_oidc_authority',
  clientId: 'your_client_id',
  redirectUri: 'http://localhost:1337/oidc-callback',
  responseType: 'code',
  scope: 'openid profile'
}

```

Check out [documentation for oidc-client-ts](https://authts.github.io/oidc-client-ts/) to see all options. In addition to the options in oidc-client-ts there is also an option to turn off automatical signin on public routes. See more about this in the section about silent signin.

### 2) Setup pinia store

Import and use PiniaOidcStore class inherited from general VueOidcStore class. It is created a new class object with constructor  function that takes your oidc config as argument.

```js
// https://github.com/elvodora/vue-store-oidc-example/blob/master/src/stores/oidc.ts

import { defineStore } from "pinia";
import { PiniaOidcStore } from "vue-store-oidc";
import type {
  PiniaOidcStoreState,
  PiniaOidcStoreGetters,
  PiniaOidcStoreActions,
} from "vue-store-oidc";
import { oidcSettings } from "../config/oidc";

const oidcStore = new PiniaOidcStore(oidcSettings)
export const useOidcStore = defineStore({
  id: "oidcAuth",
  state: () => oidcStore.State as PiniaOidcStoreState,
  getters: oidcStore.Getters as PiniaOidcStoreGetters,
  actions: oidcStore.Actions as PiniaOidcStoreActions
});
```

If you want to have some of your routes public, you can specify those as publicRoutePaths in the storeSetting argument. If you use vue-router you can in stead specify isPublic: true on the routes' meta properties (see step #8).

```js
const oidcStore = new PiniaOidcStore(oidcSettings,
  { publicRoutePaths: ['/', '/about-us'] })
```

If you use vue-router with a router base other than the default (`/`), you will want to pass your route as routeBase in the storeSetting argument.

```js
const oidcStore = new PiniaOidcStore(oidcSettings,
  { publicRoutePaths: ['/', '/about-us'], routeBase: '/app/' })
```

By default this package binds access to a valid id_token. You can change this with the isAuthenticatedBy property on the storeSetting argument so access is bound to a valid access_token in stead.

```js
const oidcStore = new PiniaOidcStore(oidcSettings,
  { publicRoutePaths: ['/', '/about-us'], routeBase: '/app/', isAuthenticatedBy: 'access_token' })
```
### 3) Setup route for Open id callback

Create a callback component. The component will be rendered during the time that the callback is made, so feel free to add any loader/spinner if you want.

```ts
<!-- https://github.com/elvodora/vue-store-oidc-example/blob/master/src/views/OidcCallback.vue -->

<template>
  <div></div>
</template>

<script setup lang="ts">
import { useOidcStore } from "@/stores/oidc";
import { useRouter } from "vue-router";

const { oidcSignInCallback } = useOidcStore();
const router = useRouter();

oidcSignInCallback()
  .then((redirectPath) => {
    router.push(redirectPath);
  })
  .catch((err) => {
    console.error(err);
    router.push("/signin-oidc-error"); // Handle errors any way you want
  });
</script>

```

Setup the route with your callback component.

```ts
// https://github.com/elvodora/vue-store-oidc-example/blob/master/src/router/index.ts

import OidcCallback from '@/components/OidcCallback'

const routes = [
  ...yourApplicationsRoutes,
  {
    path: '/oidc-callback', // Needs to match redirect_uri in your oidcSettings
    name: 'oidcCallback',
    component: OidcCallback
  }
]
```

### 4) Setup vue-router

Create the oidc router middleware with factory function piniaOidcCreateRouterMiddleware that takes your pinia store as argument.

```js
// https://github.com/elvodora/vue-store-oidc-example/blob/master/main.ts

import router from "./router";
import { OidcRouter } from "vue-store-oidc";
import { useOidcStore } from "@/stores/oidc";

const store = useOidcStore();
router.beforeEach(OidcRouter.CreatePiniaRouterMiddleware(store));
```

### 5) Optional: Control rendering in app layout or common components

The router middleware will ensure that routes that require authentication are not rendered. If you want to control rendering outside of the router-view you can use the pinia getter oidcIsAuthenticated to check authentication.

This can be done in any way you want. Here is an example of how to condition rendering against authentication in a component.

```ts
<template>
  <div v-if="oidcIsAuthenticated">
    Protected content
  </div>
</template>

<script setup lang="ts">
  import { useOidcStore } from "@/stores/oidc";
  const { oidcIsAuthenticated} = useOidcStore();
</script>

```

If you want to know not only if the user is authenticated, but if they have access to the current route you can do so by checking oidcIsAuthenticated together with meta.isPublic of current route.

```ts
<template>
  <div v-if="hasAccess">
    You have access to this route
  </div>
  <router-view></router-view>
</template>

<script setup lang="ts">
  import { useOidcStore } from "@/stores/oidc";
  import { useRoute } from "vue-router"
  
  const route = useRoute()
  const { oidcIsAuthenticated} = useOidcStore();
  const hasAccess = computed(() => {
    return oidcIsAuthenticated || route.meta.isPublic
  })
</script>
```

### 6) Optional: use access token in AJAX requests

Get the access_token from the store and set it as Bearer authentication header if you want to make authenticated AJAX requests. There is also a pinia getter that can be used to obtain the access_token (See API bellow).

```ts
import { useOidcStore } from "@/stores/oidc";
const { oidcAccesstoken } = useOidcStore()

makeRequest('get', 'https://api.example.com/path', oidcAccesstoken)
  .then((reponse) => {
    console.log(response)
  })

function makeRequest(method, url, access_token) {
  return new Promise(function (resolve, reject) {
    let xhr = new XMLHttpRequest()
    xhr.open(method, url)
    xhr.withCredentials = true
    xhr.setRequestHeader('Authorization', 'Bearer ' + access_token)
    xhr.onload = function () {
      if (this.status >= 200 && this.status < 300) {
        resolve(xhr.response)
      }
    }
    xhr.onerror = function () {
      ...
    }
    xhr.send()
  })
}
```

### 7) Optional: display signed in user info and show sign out button

Use pinia getter oidcUser to show user info. Use pinia action signOutOidc to sign out user.

```ts
<template>
  <div v-if="oidcUser">
    Signed in as {{ oidcUser.email }}
    <button @click="signOutOidc">Sign out</button>
  </div>
</template>

<script setup lang="ts">
  import { useOidcStore } from "@/stores/oidc";
  const { signOutOidc, oidcUser } = useOidcStore()
</script>
```

If you for some reason want to sign out the user only from the current application, you can use the action `removeOidcUser` in stead of `signOutOidc`.

A third option is to use the action `signOutOidcSilent`, which signs the user out at the provider in a hidden iframe (in stead of redirecting the browser window to the identity provider's server).

### 8) Optional: set specific routes as public

```js
import { PublicRouteComponent } from '@/components/PublicRouteComponent'

const routes = [
  ...yourApplicationsRoutes,
  {
    path: '/public',
    name: 'publicRoute',
    component: PublicRouteComponent,
    meta: {
      isPublic: true
    }
  }
]
```

Routes with meta.isPublic will not require authentication (you may also specify what routes are public when you create your store module, see step #2). If you have setup a silent_redirect_uri a silent signIn will be made on public routes.

If there are other parameters that you want to consider when deciding if a route is public you can also provide a function that takes the route as an argument when you create your store module:

```ts
const oidcStore = new PiniaOidcStore(oidcConfig, { isPublicRoute: (route) => route.name && route.name.startsWith('public') })
```

### 9) Optional: setup silent renew callback

```js
export const oidcSettings = {
  ...yourOidcOtherSettings,
  silentRedirectUri: 'http://localhost:1337/oidc-silent-renew.html',
  automaticSilentRenew: true, // If true oidc-client-ts will try to renew your token when it is about to expire
  automaticSilentSignin: true // If true vue-store-oidc will try to silently signin unauthenticated users on public routes. Defaults to true
}
```

### 10) Optional: setup oidc-client-ts event listeners

oidc-client-ts has an [events api](https://authts.github.io/oidc-client-ts/classes/UserManagerEvents.html) that you can choose to implement by passing a third argument into PiniaOidcStore class constructor.

```js
// https://github.com/elvodora/vue-store-oidc-example/blob/master/src/store/oidc.ts

import { defineStore } from "pinia";
import { PiniaOidcStore } from "vue-store-oidc";
import { oidcSettings } from "../config/oidc";

const oidcStore = new PiniaOidcStore(
  oidcSettings,
  { dispatchEventsOnWindow: true },
  {
    userLoaded: (user) => console.log("OIDC user is loaded:", user),
    userUnloaded: () => console.log("OIDC user is unloaded"),
    accessTokenExpiring: () => console.log("Access token will expire"),
    accessTokenExpired: () => console.log("Access token did expire"),
    silentRenewError: () => console.log("OIDC user is unloaded"),
    userSignedOut: () => console.log("OIDC user is signed out"),
    oidcError: (payload) => console.log("OIDC error", payload),
    automaticSilentRenewError: (payload) =>
      console.log("OIDC automaticSilentRenewError", payload),
  }
);
```

The events oidcError and automaticSilentRenewError are not from `oidc-client-ts`, but are implemented in `vue-store-oidc`.

If you want to listen to the events from inside your application the events can also be dispatched in the browser as custom events by vue-store-oidc (prefixed with `OidcStore:`). If you want this you pass `dispatchEventsOnWindow: true` as a storeSetting (second argument to the PiniaOidcStore class constructor).

```ts
// https://github.com/elvodora/vue-store-oidc-example/tree/master/src/store/oidc.ts
// How to make vue-store-oidc dispatch events on window

const oidcStore = new PiniaOidcStore(
  oidcSettings,
  // Optional OIDC store settings
  {
    dispatchEventsOnWindow: true
  }
)
```
#### How to listen to oidc-client-ts events on window

```ts
// https://github.com/elvodora/vue-store-oidc-example/tree/master/src/App.vue

<script setup lang="ts">

  import { onMounted, onUnmounted } from "vue";
  import { userManagerEventPrefix } from 'vue-store-oidc'

   const userLoaded = (e: any) =>  {
        console.log('I am listening to the user loaded event in OidcStore', e.detail)
  }
  const oidcError = (e: any) =>  {
        console.log('I am listening to the oidc oidcError event in OidcStore', e.detail)
  }
  const automaticSilentRenewError = (e: any) =>  {
        console.log('I am listening to the automaticSilentRenewError event in OidcStore', e.detail)
  }
...
  onMounted (() => {
    window.addEventListener(`${userManagerEventPrefix}:${userLoaded.name}`, userLoaded)
    window.addEventListener(`${userManagerEventPrefix}:${oidcError.name}`, oidcError)
    window.addEventListener(`${userManagerEventPrefix}:${automaticSilentRenewError.name}`, automaticSilentRenewError)
  })
  onUnmounted (() => {
    window.removeEventListener(`${userManagerEventPrefix}:${userLoaded.name}`, userLoaded)
    window.removeEventListener(`${userManagerEventPrefix}:${oidcError.name}`, oidcError)
    window.removeEventListener(`${userManagerEventPrefix}:${automaticSilentRenewError.name}`, automaticSilentRenewError)
  })

</script>

```

## API

The router middleware handles authentication of routes automatically, but there are also actions you can use directly. If you want you can skip the router middleware to customize the authentication and access control behaviour of your app.

```ts
<script setup lang="ts">

import { useOidcStore } from "./stores/oidc"
import { useRoute } from "vue-router"
const { 
	  // getters:
    oidcIsAuthenticated,
    oidcUser,
    oidcAccessToken,
    oidcAccessTokenExp,
    oidcIdToken,
    oidcIdTokenExp,
    oidcRefreshToken,
    oidcRefreshTokenExp,
    oidcAuthenticationIsChecked,
    oidcError,
    // actions:
    authenticateOidc, // Authenticates with redirect to sign in if not signed in
    oidcSignInCallback, // Handles callback from authentication redirect. Has an optional url parameter
    authenticateOidcSilent, // Authenticates if signed in. No redirect is made if not signed in
    getOidcUser, // Get user from oidc-client-ts storage and update it in pinia store. Returns a promise
    signOutOidc, // Signs out user in open id provider
    signOutOidcSilent, // Signs out user in open id provider using a hidden iframe
    removeOidcUser // Signs out user in pinia and browser storage, but not in open id provider
    } = useOidcStore()

    hasAccess: () => {
      return oidcIsAuthenticated || route.meta.isPublic
    }
</script> 
```