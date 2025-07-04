In EKS, an *add on* is «software that provides supporting operational capabilities to Kubernetes applications, but is not specific to the application» [^1].

Some add-ons are managed by *AWS*, some by a *marketplace*, others by the *community*.

Independently of that, every EKS cluster comes with a basis set of add-ons pre-installed, core-dns, kube-proxy and vpc-cni, though those are not the aws managed one.

Use `aws --profile Admin-Alpha001 eks describe-addon-versions` to show all versions of all possible add ons.

--

[^1]: [Amazon EKS add-ons](https://docs.aws.amazon.com/eks/latest/userguide/eks-add-ons.html)