Dev notes
=========
Remove `dev` from `setup.cfg`'s `tag_build`
```
python setup.py sdist
gpg --detach-sign --armor *.tar.gz
twine upload PyHive*
```