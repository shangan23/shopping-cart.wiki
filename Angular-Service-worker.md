JS is single-threaded. Service workers run on another single-thread sometime called a proxy layer for network call.

`ng add @angular/pwa` or `ng new app-name --service-worker`
 - manifest.json : Has icons, name, short_name, ...
 - ngsw-config.json

angular.json will be modified a little bit.

`@NgModule` -> service worker registers the script (`ngws-worker.js`).

`ngsw-config.json`
- DataGroup 
  - CacheConfig: maxSize, timeout, maxAge, strategy : freshness/performance(will not consider maxAge)
- assetGroup 
  - name
  - installMode: prefetch/lazy
  - resources
     - files
     - URLs

 




