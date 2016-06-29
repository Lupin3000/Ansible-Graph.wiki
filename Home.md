# Welcome to the Ansible-Graph wiki!

## Install Graphviz

**Install Graphviz on Mac OS X**

```
# download graphviz
$ curl -O http://www.graphviz.org/pub/graphviz/stable/macos/mountainlion/graphviz-2.36.0.pkg

# run installer
$ open graphviz-2.36.0.pkg
```

_Note: graphviz-2.36.0.pkg is also valid for Mac OS X 10.11.5 - for older versions look [here](http://www.graphviz.org/Download_macos.php)._

**Install Graphviz on CentOS 7**

```
# install via yum
$ yum update -y && yum install -y graphviz
```

**Install Graphviz on Debian**

```
# install via apt-get
$ apt-get update -y && apt-get install -y graphviz
```

_Note: more downloads for RedHat, CentOS, Fedora, Ubuntu, Solaris, Windows and etc. are [here](http://www.graphviz.org/Download..php)._

## Verify Graphviz installation

**More or less all systems**

```
$ twopi -V
twopi - graphviz version ...

$ dot -V
dot - graphviz version ...
```