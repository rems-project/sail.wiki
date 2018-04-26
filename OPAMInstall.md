# How to install sail from opam

Install opam if you haven't already: https://opam.ocaml.org/doc/Install.html

Use opam to install a version of ocaml we know works for us:
```
opam switch 4.05.0 
```
Setup environment for just installed ocaml:
```
eval `opam config env` 
```
Add our local opam repo:
```
opam repository add rems https://github.com/rems-project/opam-repository
```
Install system dependencies, on Ubuntu:
```
sudo apt-get install build-essential libgmp-dev z3
```
or homebrew:
```
brew install gmp z3
```
Install sail and it's dependencies:
```
opam install sail
```