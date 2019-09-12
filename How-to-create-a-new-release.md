## How to create a new release ##

* Check copyright notice in all elastix C++ source files
  * excluding third party source files

* Ensure tabs are never used for indentations
  * Replace each indenting tab by two spaces

* Update ITKCompilationOptions.txt
  * Commit to git: elastix/doxygen
  
* Increase version number
  * __ELASTIX_VERSION in git: elastix\Core\Install\elxBaseComponent.h
  * Tag in Git
  
* Update the manual (PDF file)
  * Rename to elastix_manual_vMAJOR.MINOR.pdf (for example "elastix_manual_v4.8.pdf")
  * Upload to http://elastix.isi.uu.nl/download/

* Generate Doxygen HTML files
  * Upload to http://elastix.isi.uu.nl/doxygen

