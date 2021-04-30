### Generate project from a template
The simplest way to generate a project using [scaffe](https://www.npmjs.com/package/scaffe) is to use `scaffe.generate`
with `src` and `target` directory. This will be equivalent to just copying and
pasting `templateDir` folder to `outDir`.
```javascript
await scaffe.generate(templateDir, outDir)
```

The template directory could have two types of files.
- That needs to evaluated as EJS files (filename prefixed by `_` e.g. `_package.json` will be copied to `package.json` with ejs-evaluated content)
- That just need to be copied exactly (normal file which will be copied as it is to output directory)

```
_package.json

{
    "name": "<%= name %>"
}
```
will be copied as
```
package.json

{
    "name": "app"
}
```
where `name = "app"`

### Passing Variables
`scaffe.generate` function takes 3 arguments. 3rd argument is the `config`, which is an object
where we can pass our `variables` which will be used by [EJS](https://ejs.co) and `overwrite` boolean
flag (default: false) to tell whether we want to overwrite current directory or not.

```javascript
const config = {
  variables: { name: "app" },
  overwrite: true,
}

await scaffe.generate(templateDir, outDir, config)
```

### Add/Ignore files
We can explicitly add files to the output project even if they
aren't a part of the current template folder.

- Source path also supports glob pattern, scaffe uses [fast-glob](https://www.npmjs.com/package/fast-glob) behind the scene to track files
- Target path should end with "/" if trying to infer a directory when using `add` or `ignore`
- `add` function will not preserve the folder hierarchy

```javascript
const config = {
  variables: { name: "app" },
  overwrite: true,
}

await scaffe.generate(templateDir, outDir, config)
  .add("../common/assets/**/*", "assets/");

// OR

const s = scaffe.generate(templateDir, outDir, config)

if(addCommonAssets){
  // In this case, we appended target path with "/" to show that we want all the files tracked by
  // src glob string in assets folder
  // if we choose to not end with "/" than this will dump content of any 1 file to "assets" file
  s.add("../common/assets/**/*", "assets/")
}

await s
```
#### Ignore files
```javascript
const config = {
  variables: { name: "app" },
  overwrite: true,
}

await scaffe.generate(templateDir, outDir, config)
  .ignore("docs/**/*")

// OR

const s = scaffe.generate(templateDir, outDir, config)

if(dontAddDocs){
  // In this case, we appended target path with "/" to show that we want all the files tracked by
  // src glob string in assets folder
  // if we choose to not end with "/" than this will dump content of any 1 file to "assets" file
  s.ignore("docs/**/*")
}

await s
```

### Catching Errors
The ideal way to catch errors in scaffe is to use try-catch clause.

```javascript
try {
  const s = scaffe.generate(templateDir, outDir, config)
} catch(err) {
  console.log(err)
}

s.ignore("docs/**/*")

try { await s } catch(err) { console.log(err) }
```

### NOTE
- All source paths in `add` and `ignore` should be relative to `templateDir`
- All target paths in `add` and `ignore` should be relative to `outDir`
- Adding a file using `add` which already exist in the template or had been previously added by `add` will get overridden
```javascript
scaffe.generate(templateDir, outDir, { overwrite: true, variables: { name: "app" })
  .add("../common/assets/logo.png", "assets/logo.png") // this will get ignored
  .add("../common/assets/logo.png", "assets/icon.png")
```
