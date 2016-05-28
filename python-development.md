# IDE
* [LiClipse](http://www.liclipse.com/)

## interactive console
* PyDev interactive console requires "127.0.0.1" in no_proxy
* Add sub directory to PYTHONPATH on the project properties.

## eclipse window manager issue
* Don't use GTK3
```
vi ~/.local/share/applications/liclipse.desktop
-- Exec=/home/dshwang/workspace/eclipses/liclipse/LiClipse
++ Exec=env SWT_GTK3=0 /home/dshwang/workspace/eclipses/liclipse/LiClipse
```

# auto indent
```
/usr/share/doc/python2.7/examples/Tools/scripts/reindent.py <file>
```

or

```
> pip install reindent --user
> reindent *.py
```

# Docker
* [Docker get start](https://docs.docker.com/linux/)

# SciPy
## install
```
sudo apt-get install python-numpy python-scipy python-matplotlib python-pandas python-sympy python-nose
pip install ipython
pip install notebook --upgrade
```

## referece
* [Install](http://www.scipy.org/install.html)
* [Scipy Lecture Notes](http://www.scipy-lectures.org/)
* [Github](https://github.com/scipy/scipy)
* [Docs](http://docs.scipy.org/doc/)
* [SciPy Tutorial](https://docs.scipy.org/doc/scipy/reference/tutorial/index.html)
* [Numpy for Matlab users](https://docs.scipy.org/doc/numpy-dev/user/numpy-for-matlab-users.html)
* [matplotlib gallery](http://matplotlib.org/gallery.html)
* [SciPy 2015 Scikit-learn Tutorial](https://github.com/amueller/scipy_2015_sklearn_tutorial): It's the best tutorial among what I've seen.
* [SymPy](http://docs.sympy.org/dev/tutorial/intro.html), [plotting](http://docs.sympy.org/latest/modules/plotting.html)

# command
## os
```
import os
os.chdir("/d/workspace/practice/machine_learning/deep_learning_udacity/playground")
os.getcwd()
os.environ['PYTHONPATH'].split(os.pathsep)
```

