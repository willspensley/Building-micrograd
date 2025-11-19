# Building-micrograd
Building Andrej Kapathy's micrograd from scratch


A key moment in building this Autograd system was kaparthys commment about how backpropagation is fundementally the only operation you need to train neural networks and the rest is actually effeciency. 

When Training larger networks, the use of tensors which are packaged scalar values in large arrays, can then utlise the parraellism inherent with CPU/GPUs. 


## Building the autograd engine
<img width="1540" height="202" alt="image" src="https://github.com/user-attachments/assets/8ff66899-b9c8-4909-8bbe-8c7ae1d37fcc" />
