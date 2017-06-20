# MeVisLab interface for `elastix` #

A set of [MeVisLab](http://www.mevislab.de) modules have been created that provide an interface for `elastix`, at the commandline level. 

## Purpose ##

* to simplify calling `elastix` and `transformix` from within MeVisLab.
* to simply generate and edit `elastix` parameter files.

## Requirements ##

A (Windows) PC with MeVisLab installed and with the `elastix` binaries.

The modules were tested on Windows with MeVisLab 2.1 32 and 64bit only. Visual Studio is not required for the `elastix` modules. They might also work in a Linux or Mac environment.

## Download ##

The `elastix` MeVisLab modules are part of the [MeVisLab Community Sources](http://mevislabmodules.sourceforge.net/). See further instructions on how to download and install these sources [there](http://mevislabmodules.sourceforge.net/).

## Usage ##

In the MeVisLab Community Sources you will find the three macro modules that offer an interface with `elastix` functionality:
* **Elastix**: for calling the commandline program `elastix` on the input images of the module. It reads the result of `elastix` and loads it into the output(s) of the module.
* **Transformix**: for calling the commandline program `transformix` on the input image of the module. It reads the result of `transformix` and loads it into the output of the module.
* **ElastixParameterFile**: for reading, editing and writing of `elastix` parameter files. 
* **CallElastix**: just configure a commandline call for `elastix` and `transformix`, without writing and reading any images from within MeVisLab.

See the documentation of the modules itself, and their example networks, for more detailed instructions.

## About ##

These modules were developed by [Marijn van Stralen](http://www.isi.uu.nl/people/?marijn), Image Sciences Institute, UMC Utrecht, the Netherlands.

<table>
<tr><th colspan="2">Sample gallery</th></tr>
<tr>
<td><img src="https://github.com/SuperElastix/elastix/wiki/images/ElastixMevislabNetwork.png" alt="MeVisLab network" width="300"></td>
<td><img src="https://github.com/SuperElastix/elastix/wiki/images/ElastixParameterFileGUI.png" alt="MeVisLab GUI" width="300"></td>
</tr>
<tr>
<td>An example MeVisLab network using the <tt>elastix</tt> modules</td>
<td>A screenshot of the ElastixParameterFile user interface</td>
</tr>
</table>
