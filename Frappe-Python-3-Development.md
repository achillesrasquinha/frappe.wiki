##### Bench Development
* Clone Bench
* Checkout from `py3dev`
* Enter into your `bench` repository.
* Create virtual environments.

```
$ make mkvenv2 # Python 2 Testing
```

```
$ make mkvenv3 # Python 3 Testing
```

* 

```
$ make install PYTHON_ENVIRONMENT=[2|3]
```

```
$ make test PYTHON_ENVIRONMENT=[2|3] # py.test + coverage (TODO)
```