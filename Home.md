**Welcome to the apophysis j wiki!**
<p align="right"><b>[[Launch Apophysis-J as a web start application|/jnlp/apophysis-j.jnlp]]</b></p>


apophysis-j is a port in java of the famous fractal flame editor apophysis for Windows. It is based on the version 2.07 beta of apophysis. It should run on any machine equipped with a decent java environment (1.5 or higher) and bring the capabilities of this wonderful program to mac and linux users at last.
Due to the way memory is allocated by an executable jar, only images of limited size can be rendered internally if the program if started by double-clicking the icon. You have to use the command line to control the memory usage. Also, like the Windows version, apophysis-j can rely on the standalone flam3 renderer to produce final images.


                                    [[/images/screensmall.jpg]]


**Source**

The source is released under the [[GPL|http://www.gnu.org/licenses/gpl.html]] license.

**Plugins**

Apophysis-j supports java plugins. That is, you can write your own java class describing the computation to be done for a given variation, compile it, and make it known by apophysis-j. Use git to clone this repository: **git@github.com:mebigfatguy/apophysis-j.git** to get the source code. It contains everything you need to create your own variations, including a set of examples translated from existing delphi plugins. Of course, you need a java developer kit (jdk 1.5 or higher) to be able to compile java programs. 

Here is a set of 41 plugins already translated from delphi to java : [[plugins|/plugins/plugin-bin.zip]]
The content of the binary archive is to be copied into the plugin directory:
     Under windows %HOMEPATH%\.apophysis-j\plugins\apophysis 
     Under linux and mac $HOME/.apophysis/plugins/apophysis 

[[History of Changes]]     |     [[Useful Links]] 