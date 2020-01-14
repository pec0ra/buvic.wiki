
Anybody is welcome to contribute to BUVIC. 

# License

BUVIC is published under the `GNU General Public License version 3` (GPL v3). See [LICENSE.md](https://github.com/pec0ra/buvic/blob/master/LICENSE.md) for more details.


# Code style

We use [black](https://github.com/psf/black) code style since it is compliant with PEP guidelines and the black formatter makes it easy to
format the code automatically. We choose a line length of 140 to better use modern wide screens.

If you want to use the black formatter, install it with
```
pip install black
```
and then run the command
```
black --line-length 140 . -t py37
```

# Releases

Releases have a version in the form `vMAJOR.MINOR` (e.g `v1.2`).

**The recommended way** to create a release is to do it in the [github](https://github.com/pec0ra/buvic/releases) interface.
Click on the button `Draft a new release`, enter the version (e.g. `v1.2`) as tag and release title and the changelog as description.

Docker hub will automatically build the corresponding docker image (Note: it takes about half an hour until the images are built).

If you don't have access to github, it is also possible to create a release with git by creating a new tag with the
 version as a name:
```
git tag v1.2 -a -m "UV Server v1.2"
```
and push it to github:
```
git push --tags
```

