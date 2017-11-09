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

# book.component.html

```html
<div class="card mb-4">
  <div class="card-body bg-light">

    <div class="img-thumbnail float-right">
      <img src="//api.angular.schule/avatar/{{ book.rating }}">
    </div>

    <div class="card-title">
      <h2>{{ book.title }} - {{ book.rating }}</h2>
    </div>

    <p>
      {{ book.description }}
    </p>

    <button class="btn btn-secondary">-1</button>
    <button class="btn btn-danger">+1</button>
  </div>
</div>
```

# Taking Screenshots with Protractor
http://blog.ng-book.com/taking-screenshots-with-protractor/