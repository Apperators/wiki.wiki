## What is Kubernetes ?
[Kubernetes](https://kubernetes.io/) is a container orchestration tool. Though it can be used with different kinds of containers, it's mostly known as the go-to for managing deployments using Docker containers.

### What It Does NOT Do
Kubernetes does not create hosting machines or docker images! 

### What It Does
It uses the configuration files you give it to create and manage container instances.

## Cheat Sheets
[https://kubernetes.io/docs/reference/kubectl/cheatsheet/](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)

[https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#create](https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands#create)

## Tutorials                
[https://kubernetes.io/docs/tutorials/](https://kubernetes.io/docs/tutorials/)      
[Kubernetes Tutorial for Beginners](https://www.youtube.com/watch?v=X48VuDVv0do) 3.5 hours

*There are also great paid courses you can find on Udemy and other course sites.*             
**Like this one:** [https://www.udemy.com/course/certified-kubernetes-administrator-with-practice-tests/](https://www.udemy.com/course/certified-kubernetes-administrator-with-practice-tests/)

## Helpful Commands

Alias commands to save time:
* ``alias k=kubectl``
* ``alias c=clear``
* ``export dry=“--dry-run=client -o yaml”``
etc...

Use grep to find things quickly:
* ``kubectl get pods --show-labels | grep “<label>” -c``
* ``kubectl describe nodes control plane | grep Taint -A <num>``
* Multiple values
  * ``k get pods --show-labels | grep 'env=prod\|tier=frontend’``
  * ``k get pods --show-labels | grep -E 'env=prod|tier=frontend’``

Encoding:
* ``echo -n “string” | base64``
* ``echo -n “xiow=ef” | base64 —decode``

Don't forget to use the ``-h`` flag:
* ``kubectl create -h``
* ``kubectl expose -h``
etc...