# Ng Event Options Wiki

## Getting started

### Prerequisites

Depends on latest Angular

    "dependencies": {
      "@angular/common": ">=8.0.0",
      "@angular/core": ">=8.0.0"
    }

### Installation

To install the module using `npm` use:

    npm install ng-event-options@latest

The module is bundled using [ng-packagr](https://github.com/dherges/ng-packagr) and is published with several module formats:

* FESM2015
* FESM5
* UMD

### Importing

If you are using the [angular-cli](https://github.com/angular/angular-cli/), all you need to do is install and import the `NgEventOptions` module in your `AppModule` and you are good to go:

    @NgModule({
        imports: [
            // ...,
            NgEventOptionsModule
        ],
        // ...
    })
    export class AppModule {}

## Usage

To use the `EventManager` which comes with this module, you have to bind an event like you are used to, add a dot (`.`), and state your desired options after. Case is relevant, the order is not and everything defaults to `false`. As long as it makes sense you can use all the options together, apart from the `preventDefault` and `passive`, because this natively throws an error.

### Options

* p (creates a [passive](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener#Improving_scrolling_performance_with_passive_listeners) event)
* c (captures the event in the [capture](https://www.w3.org/TR/DOM-Level-3-Events/#event-flow) phase)
* o (after firing the event once, the listener will be removed)
* n (add the event listener outside the [`NgZone`](https://angular.io/api/core/NgZone))
* s (stop the event from bubbling any further, using [`stopPropagation`](https://developer.mozilla.org/en-US/docs/Web/API/Event/stopPropagation) and [`stopImmediatePropagation`](https://developer.mozilla.org/en-US/docs/Web/API/Event/stopImmediatePropagation))
* d (preventing default browser behaviour using [`preventDefault`](https://developer.mozilla.org/en-US/docs/Web/API/Event/preventDefault)
* b (only add listener when current environment is a [browser](https://angular.io/api/common/isPlatformBrowser) for usage in [Angular Universal](https://github.com/angular/universal))
* \* (forces the usage of the `ngEventOptions` EventManager)

### Operators

* th{time = 50, immediate = 0} (throttles the event for the given time. Set immediate to start on the leading edge.
* db{time = 50, immediate = 0} (debounces the event for the given time. Set immediate to start on the leading edge.

### Examples

    <button (mousedown.pcon)="onClick($event)">Click</button>

This will create a `mousedown` event on the button which is passive (`p`), will be fired on the capture (`c`) phase, will only be fired once (`o`), and is running outside the `ngZone` (`n`) .

    <div (mousedown.sn)="$event"></div>

This creates an event which prevents bubbling up the `DOM` on `mousedown`

    <div (mousemove.p|th{100})="onMouseMove($event)"></div>

This will create the event in passive mode, and only fire it after `100ms`

    <div (mousemove.*|db{100,1})="onMouseMove($event)"></div>

This will debounce the event with `100ms` and will fire immediately after first invocation 

### Quirks

To add a `keydown`, `keyup`, `keypress` event with just one event option, you have to use the `*` `ForceSymbol`:

(these are all valid)

    <input (keydown.p*)="onKeyDown($event)">
    <input (keyup.o*)="onKeyUp($event)">
    <input (keypress.*d)="onKeyPress($event)">
    <input (keydown.pc)="onKeyDown($event)">
    
This is to prevent collision with the native Angular key mapping event handling