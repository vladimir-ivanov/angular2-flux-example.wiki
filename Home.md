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

import "rxjs";

import "flux";
import "immutable";`