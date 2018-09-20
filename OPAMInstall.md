# How to install sail from opam

Install opam if you haven't already: https://opam.ocaml.org/doc/Install.html

Use opam to install a version of ocaml we know works for us:
```
opam switch 4.06.0 
```
Setup environment for just installed ocaml:
```
eval `opam config env` 
```
Add our local opam repo:
```
opam repository add rems https://github.com/rems-project/opam-repository.git
```
Install system dependencies, on Ubuntu:
```
sudo apt-get install build-essential libgmp-dev z3
```
or homebrew:
```
brew install gmp z3
```
Install sail and its dependencies:
```
opam install sail
```
If all goes well then you'll have sail in your path:
```
which sail
sail --help
```
Some source files that sail uses are found in at ``opam config var sail:share`` (e.g. for ``$include <foo.sail>``) but sail should find those when it needs them.