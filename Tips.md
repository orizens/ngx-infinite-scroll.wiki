This page should reference any tips, tutorials examples and other useful tips.

## Usage With Build Tools

### Angular-Cli
There's a solution for that (adopted from [ng boostrap issue](https://github.com/valor-software/ng2-bootstrap/issues/208)):  
add angular2-infinite-scroll to system-config.ts: 
```typescript
const barrels: string[] = [
  // other Angular specific barrels...

  // other Thirdparty barrels.
  // add this one:
  'angular2-infinite-scroll',

  // other App specific barrels.
];
```
update system config as well in the **system-config.js**: 
```typescript
System.config({
  map: {
    '@angular': 'vendor/@angular',
    'rxjs': 'vendor/rxjs',
    'main': 'main.js',
    'angular2-infinite-scroll': 'vendor/angular2-infinite-scroll'
  },
  packages: cliSystemConfigPackages
});
``` 

add this to **vendorNpmFiles** **angular-cli-build.js**:  
```typescript
'angular2-infinite-scroll/**/*.js'
``` 

### Webpack
No special handling is needed. Simply import with: 
```typescript
import { InfiniteScroll } from 'angular2-infinite-scroll';
```