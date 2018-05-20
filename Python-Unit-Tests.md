## [Behave](https://github.com/behave/behave)
BDD for Python
***
Directory Structure: <br>

kitt_cloud <br/>
├── utils <br/>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── __init__.py <br/>
│&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── myscript.py  <br/>
└── test  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;├── myscript.feature  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── steps  <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── myscript_test.py  <br/>

***
features:
* Defines our behaviour scenarios

steps:
* Defines the step implementation for each scenario

`behave kitt_cloud/test`