# Welcome to PAIO

PAIO is a general-purpose Software-Defined Storage (SDS) framework that enables system designers to build custom-made data plane stages. 
It is implemented in C++ as a user-level library, so developers can create new data plane stage implementation and integrate them in different layers/systems as they wish.

PAIO eases the implementation of complex storage mechanisms (e.g., I/O schedulers, caches, and token-buckets) that can adapt to different I/O workflows and policies.
A data plane stage built with PAIO allows the classification and differentiation of I/O requests, and the enforcement of different mechanisms according to user-defined storage policies.

* insert description of where PAIO can be applied
* PAIO is thread-based
* PAIO can be embedded in the layer, and provides an API to bla bla bla 

### Features
* **Programmable and extensible building blocks.**
* **Fine-grained control over I/O.**
* **Control interface.**

### Getting started
* setting up PAIO (README)
* creating rules, enforcement objects, ... (check the table)