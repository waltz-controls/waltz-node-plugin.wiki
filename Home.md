# Release

1. Generate docs:

```
documentation build src/** -f html -o docs
```

2. npm clean, build, publish

```
npm run clean
npm run build
npm publish
```

3. Git tag:

```
git tag {version}
git push --tags
```
