Welcome to the angular2-flux-example wiki!

# Testing in angular2

The obvious tool of choice here is karma js with jasmine (enforced by the angular2/testing module, and also angular2 internal tests.

The key concept which we apply in all test is to stub / spy on all external dependencies and the methods called within the unit itself. 

A small exception would be static methods from generic libraries e.g. Array.forEach, underscorejs etc, which do not hold state. 

In such cases they could be either stubbed e.g. to simplify the result or mock the behaviour of them.
Angular provides a great way to do so easily with the dependency injection in the core of its framework.

Angular2 has got three types of concepts, which require slightly different setup of tests and logic of testing - Components, Pipes and Services.

The easiest of all is Pipes, as they behave as/ are essentially static methods.

First of all lets define the important bits in karma.conf.js file:

`  config.set({
        frameworks: ['jasmine', 'es6-shim'],
        files: [
            'src/vendors.ts',
            'node_modules/zone.js/dist/jasmine-patch.js',
            {pattern: 'test/**/*-spec.ts', watched: false}
        ],
        preprocessors: {
            'src/vendors.ts': ['webpack', 'sourcemap'],
            'test/**/*-spec.ts': ['webpack', 'sourcemap']
        },
        webpack: {
            resolve: {
                root: __dirname,
                extensions: ['', '.ts', '.js', '.json']
            },
            devtool: 'inline-source-map',
            module: {
                loaders: [
                    {
                        test: /\.tsx?$/, loader: 'ts-loader', exclude: [
                        /node_modules/
                    ]
                    }
                ]
            }
        }`

where src/vendors.ts contains the import statemens for all vendor dependencies e.g.
`import "es6-promise";

import "es6-shim";

import "reflect-metadata";

import "zone.js/dist/zone-microtask";

import "zone.js/dist/long-stack-trace-zone";

import "angular2/platform/browser";

import "angular2/platform/common_dom";

import "angular2/core";

import "angular2/router";

import "angular2/http";

import "rxjs";`

Next testing a Pipe:
import {Pipe} from "angular2/core";

@Pipe({ name: "upperCase" })
export class UpperCasePipe {
    transform(value: string) {
        return value.toUpperCase();
    }
}

and the test for it:

import {
    it,
    describe,
    expect
} from "angular2/testing";
import {UpperCasePipe} from "../../src/home/upper-case-pipe";

describe("UpperCasePipe", () => {
    it("should convert the string passed to it to uppercase", () => {
        let upperCasePipe = new UpperCasePipe();

        expect(upperCasePipe.transform("angular2 ")).toEqual("ANGULAR2 ");
    });
});

The test here can be simply done without involving the angular injector - which makes the code framework agnostic. 
The import statements can also be excluded, as they are just wrapper for the global.it, global.describe etc, injected by jasmine into the global object. Not much of an advantage here except perhaps some of the jasmine d.ts definitions come for free.
So the following also works (which can be ported to any framework as it is ECMA6 compliant):

import {UpperCasePipe} from "../../src/home/upper-case-pipe";

describe("UpperCasePipe", () => {
    it("should convert the string passed to it to uppercase", () => {
        let upperCasePipe = new UpperCasePipe();

        expect(upperCasePipe.transform("angular2 ")).toEqual("ANGULAR2 ");
    });
});

or alternatively (not my preferred approach) the pipe can be tested within the context of a template - e.g. testing it's selector

import {BrowserDomAdapter} from "angular2/src/platform/browser/browser_adapter";
import {Component} from "angular2/core";
BrowserDomAdapter.makeCurrent();

import {
    it,
    injectAsync,
    fdescribe,
    expect,
    TestComponentBuilder
} from "angular2/testing";
import {UpperCasePipe} from "../../src/home/upper-case-pipe";

@Component({
    selector: "home",
    pipes: <any>[UpperCasePipe],
    template: "<h3>{{message|upperCase}}</h3>"
})
class TestComponent {
    message = "Hello";
}

fdescribe("UpperCasePipe - test the injector selector", () => {
    it("should wrap content", injectAsync([TestComponentBuilder], (tcb) => {
        return tcb.createAsync(TestComponent).then((fixture) => {
            fixture.detectChanges();
            let compiled = fixture.debugElement.nativeElement;

            expect(compiled.innerText).toContain("HELLO");
        });
    }));
});

