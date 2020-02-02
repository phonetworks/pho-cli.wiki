## Requirements

* PHP 5.5+
* Upgraded[Box](https://github.com/humbug/box) -- used to be https://github.com/box-project/box2 👎

## Process

```shell
box build
mv pho.phar ~
git checkout gh-pages
mv ~/pho.phar ./
sha1sum pho.phar > pho.phar.version
git commit -am "version bump" && git push
git checkout master
```

> On Mac, since sha1sum is not installed by default, one needs to run
> ```brew install md5sha1sum```