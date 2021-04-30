#### Generate a project from a template directly

```javascript
await scaffe.generate(templateDir, outDir, { overwrite: true, variables: { name: "app" })
```

#### Add or ignore files from folders that are outside of template
- All source paths in `add` and `ignore` should be relative to `templateDir`
- All target paths in `add` and `ignore` should be relative to `outDir`

```javascript
await scaffe.generate(templateDir, outDir, { overwrite: true, variables: { name: "app" })
  .add("../common/assets/logo.png", "assets/logo.png");
```

**NOTE:** using multiple `.add` with same source path will override the previous mapping
```javascript
scaffe.generate(templateDir, outDir, { overwrite: true, variables: { name: "app" })
  .add("../common/assets/logo.png", "assets/logo.png") // this will get ignored
  .add("../common/assets/logo.png", "assets/icon.png")
```

Ignore some files
```javascript
scaffe.generate(templateDir, outDir, { overwrite: true, variables: { name: "app" })
  .ignore("docs/**/*")
  .ignore("bin/app.zip")
```