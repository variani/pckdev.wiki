Welcome to the pckdev wiki!

Official CRAN pages
* [http://cran.r-project.org/doc/manuals/R-exts.html#Submitting-a-package-to-CRAN](http://cran.r-project.org/doc/manuals/R-exts.html#Submitting-a-package-to-CRAN)
* [http://cran.r-project.org/web/packages/policies.html](http://cran.r-project.org/web/packages/policies.html)

Tutorials
* R package development, Markus Gesmann [(html slides)](http://mages.github.io/R_package_development/)

Discussions

via [r.789695.n4.nabble.com](http://r.789695.n4.nabble.com/Proper-way-to-implement-package-internal-functions-td4669360.html)

> To avoid them you can create a *.Rd file listing all the undocumented functions 
> in your package with an alias for the name of each such function and a 
> "usage" line for each such function.  Only a mild pain in the pohutukawa, 
> and it only needs to be done once.  (Possibly with some updating if new 
> undocumented functions are added to the package.)  