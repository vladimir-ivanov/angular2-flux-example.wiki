Welcome to the angular2-flux-example wiki!

Testing in angular2

The obvious tool of choice here is karma js with jasmine (enforced by the angular2/testing module, and also angular2 internal tests.

The key concept which we apply in all test is to stub / spy on all external dependencies and the methods called within the unit itself. 

A small exception would be static methods from generic libraries e.g. Array.forEach, underscorejs etc, which do not hold state. 

In such cases they could be either stubbed e.g. to simplify the result or mock the behaviour of them.
Angular provides a great way to do so easily with the dependency injection in the core of its framework.

Angular2 has got three types of concepts, which require slightly different setup of tests and logic of testing - Components, Pipes and Services.

The easiest of all is Pipes, as they behave as/ are essentially static methods.

First of all lets define the karma.conf.js file:

`  config.set({
        basePath: '',
        frameworks: ['jasmine', 'es6-shim'],
        files: [
            'src/vendors.ts',
            'node_modules/zone.js/dist/jasmine-patch.js',
        //    { pattern: 'dom-adapter-config.js', watched: false },
            {pattern: 'test/**/*-spec.ts', watched: false}
        ],
        exclude: [],
        preprocessors: {
      //      'dom-adapter-config.js': ['webpack'],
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
                    },
                    {test: /\.json$/, loader: 'json'},
                    {test: /\.html$/, loader: 'raw'}
                ]
            },
            stats: {colors: true, reasons: true},
            debug: false
        },`

