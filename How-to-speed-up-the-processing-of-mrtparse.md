It is possible to speed up the processing of mrtparse by using PyPy.
## INSTALL
```
$ pypy setup.py install
```

## EXAMPLE
### result of using python
```
$ date
Sun Jun 29 01:07:58 JST 2014
$ python exabgp_conf.py latest-bview.gz > ~/python.out
$ date
Sun Jun 29 01:16:33 JST 2014
```
### result of using PyPy
```
$ date
Sun Jun 29 01:16:46 JST 2014
$ pypy exabgp_conf.py latest-bview.gz > ~/pypy.out
$ date
Sun Jun 29 01:18:38 JST 2014
```