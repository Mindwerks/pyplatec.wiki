# From Linux

The suggested approach is to use a specific docker image: [https://github.com/ogrisel/python-winbuilder](https://github.com/ogrisel/python-winbuilder)

To do that install docker. In Ubuntu you can do that with:

```bash
sudo apt install docker.io
```

Supposing you have the pyplatec code check out under ~/repos/pyplatec run:

```bash
docker run -t -i -v ~/repos:/code ogrisel/python-winbuilder bash
```


