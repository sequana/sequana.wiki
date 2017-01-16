We switched from nosetests to pytest in Jan 2017. 

The main reason was to have more flexibility on the testing of the PyQt application. 

pytest works as a set of plugins. Install those packages:

``` 
pip install pytest
pip install pytest-cov
pip install pytest-qt
pip install pytest-xdist   
pip install pytest-mock 
```
The first is the main package, the second is required for coverage. The third provides fixtures for Qt testing and the fourth is used to use several CPU during testing.

The setup.Cfg has been changed to use the coverage so you must install the second one. The tests use qtbot fixture provided by the third package. Only the fourth one is currently optional. The fifth one is convenient to implement mocking of classes and functions.



