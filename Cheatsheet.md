### CLI
* `npm install -g @angular/cli` - For ng command 
* `ng new <nameOfTheApp>` - For creating application, it's a boilerplate command to setup an application
* `ng g c <folderName>/<componentName>` - For creating component. the last parameter can be used to set the component under src/app or src/app/<folderName>/<componentName>
* `ng g s <folderName>/<componentName>` - For creating services. the last parameter can be used to set the service under src/app or src/app/<folderName>/<componentName>
* `ng g class <folderName>/<componentName>` - For creating models. the last parameter can be used to set the model under src/app or src/app/<folderName>/<componentName>
* `ng add <npmModules>` - For installing npm module through ng command

***
### OOPS
* `@Input()`  -> (Component Class) decorator function for passing property from Parent to child 
* `Injectable` -> (Services Class) Used by Data services to inject inside Component.
* `Observable` -> (RxJs) used for observing the function or object on change. Mostly used by httpClient
* `Subject` -> (RxJs) used for signalling/messaging across the components by creating an instance for the Subject class
* `subscribe()` -> All observers can be subscribed for changes to react immediately.
* `constructor(private <someName>:<Services>)` -> Dependency Injection 
* `ActivatedRouter` -> (@angular/router) is a Dependency Injection and Observable, use `paramMap.subscribe()`

***
### Bindings
* `[attribute]` - (.html) property binding; 
* `{{expression}}` - (.html) interpolation
* `[attribute]` = "expression"  - (.html) One way binding
* `(event) = "statement"` - (.html) Event Binding; `statement` is a function; `event` is like click,change..etc
* `routerLink`- (.html) Link Binding. `[routerLink]="['/products',id]"` (if dynamic params); routerLink="/cart" (if static)

***
### Directives (.html)
* `ngIf` -  if loop directives
* `ngFor` - for loop directives `(let i in [1,2,3,4])`
* Template Driven Forms (FormsModule)
1. `ngForm` - imported from `FormsModule`, used in template driven forms
1. `ngSubmit`- to submit the form
1. `ngModel` - To bind the form fields, for two way property binding use `[(ngModel)]` e.g `#<fieldName>="ngModel"` - for using form field properties; `[(ngModel)]="<fieldName>"`
* `ngClass` - Dynamic class binding based on literals e.g `[ngClass]="{ 'is-invalid': password.touched && password.invalid }"`
*** 
### Form Field Properties
* `valid`: when `required` attribute is set, the valid will be false if the user did not enter the value.
* `invalid`: when `required` attribute is set, the invalid will be true if the user did not enter the value.
* `touched`: will be false until the user touches the field and moves to other (onblur)
* `untouched`: will be true until the user touches the field and moves to other (onblur)
* `dirty`: will be true if the user types once and resets to false on form reload. 
* `pristine`: will be true if the user types once and resets to false on form reload.
***
### Pipes
* `currency` - (.html) pipe used for displaying the currency by code `{23 | currency:'INR'}` outputs `₹23`
* `number` - (.html) pipe used for displaying the integer with two decimals `{23.3435 | number}` outputs `₹23.34`
***
### Modules
* FormsModule - Template driven form module
* HttpClientModule - for HTTP request
