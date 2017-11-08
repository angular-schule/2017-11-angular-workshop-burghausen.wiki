Welcome to the 2017-11-angular-workshop-burghausen wiki!


## webpack.config.js
```
// webpack.config.js
module.exports = {
    entry: './app.ts',
    output: { filename: 'bundle.js' },
    resolve: {
        extensions: ['.ts']
    },
    module: {
        rules: [
            {
                test: /\.ts$/,
                use: [{ loader: "ts-loader" }]
            }
        ]
    }
}
```