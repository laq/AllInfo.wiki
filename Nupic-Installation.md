For installing nupic there were many troubles. The first thing to do is use a contained clean version of python where clean libraries with the specific versions can be used.

this is done by virtualenv
`virtualenv ENV`
would create the environment, which is run by `source ENV/bin/activate`
the source is so that it runs in current shell and not in a new one, which would lead to no effect.


Then following the readme everything goes fine, until trying to run cpu.py, which uses matplot lib which is not installed.

For that [this](http://www.stevenmaude.co.uk/2013/09/installing-matplotlib-in-virtualenv.html)  guide is used.

The main steps are:
* install libpng12-dev (from apt)
* install libfreetype6-dev (from apt)

Then `pip install matplotlib` should work.

If as in the link show() shows nothing, the matplotlib.rc found by
`import matplotlib
print(matplotlib.matplotlib_fname())`
should be moddified. Change the backend from agg to other, the post suggests gtkagg, I preffered to use Qt4Agg .

For the QT4 to work:
* install python-qt4-dev (from apt)
then make sim links to
* PyQt4 
* sip.so
from /usr/lib/python2.7/dist-packages/ to  ENV/lib/python2.7/site-packages/   being ENV the new environment made.

a General script is found [here](http://stackoverflow.com/questions/1961997/is-it-possible-to-add-pyqt4-pyside-packages-on-a-virtualenv-sandbox/9716100#9716100)
