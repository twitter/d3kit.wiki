> [Wiki](Home) ▸ **Developing d3Kit**

### One-time setup

1) Install these command line tools:

- bower   -- http://bower.io/
- node.js -- http://nodejs.org/

2) Load development tool and javascript dependencies:

```
  npm install
  bower install
```

### Normal workflow

- Run grunt to automatically build the D3Kit distribution when one of the source files has changed.

```
  grunt
```

- Run unit test. This will run once, then watch for file changes and re-run the tests automatically.

```
grunt test
```

- Build library once (will create files in the dist folder)

```
grunt build
```

- See all available grunt tasks:

```
  grunt --help
```
