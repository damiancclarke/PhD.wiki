### Replication Code for Essays on Fertility and Family Size
![Essays on Fertility and Family Size](https://github.com/damiancclarke/PhD/blob/master/wiki/header.png "Essays on Fertility and Family Size")


1. <a href="#intro">Introduction to this wiki</a>
1. <a href="#code">Code and data</a>
1. <a href="#unix">Replicating the thesis on Unix systems</a>
1. <a href="#windows">Replicating the thesis on Windows</a>
1. <a href="#mac">Replicating the thesis on Mac</a>
1. <a href="#FTP">Downloading a zip file and running by hand</a>




<a name="intro" />
## Introduction to this wiki

This page contains all source code and data, as well as past versions of the source code for the thesis "Essays on Fertility and Family Size".  This thesis consists of four separate chapters, and these can be replicated individually or all together.  Below, details are provided regarding replicating tables and figures, accessing data, and running the source code to generate the entire project.  If you are interested in this code but are not familiar with github, further details are provided below.  If you are familiar with github, simply clone this repository, and refer to the specific instructions for your operating system (Unix, Windows, or Mac) provided in the sections below.  If you are interested in examining particular source files, these can also be downloaded individually on the Source pages [for](https://github.com/damiancclarke/PhD/tree/master/twins/source) [each](https://github.com/damiancclarke/PhD/tree/master/planB/source) [chapter](https://github.com/damiancclarke/PhD/tree/master/spillovers/source).  

These source pages contain the final versions of all code which has produced the results contained in the thesis.  However, if you are interested in earlier versions of any particular script, these can be found by clicking on the script, and then on the history button at the top right hand side of the script.  This allows you to see all prior versions of the code, as well as compare the final version and prior versions side by side.
***



<a name="code" />
## Code and Data
This thesis is created using a number of microdata sources, including DHS Surveys and administrative birth and fetal death data from a number of countries.  The thesis consists of various chapters, each with their own code and data.  These are described in turn below.  Source code from each chapter automatically exports figures and tables as .eps files (figures), and .tex files (tables) into the "figures" and "tables" folders (respectively) in the folder for each chapter.  Source files be run one-by-one in R, Stata, or Python (as necessary) if individual tables and images are desired.  The sections below provide specific instructions depending on the operating system used.  In these sections, I assume that you have git installed to download this Repository to your system.  If you prefer to download a zip file without using git, please refer to the section: <a href="#FTP">Downloading a zip file and running by hand</a>.


### The Twin Instrument
This chapter was written with Professor Sonia Bhalotra, and an alternative repository including additional code is available on [the web](https://github.com/damiancclarke/twins).  To replicate the analysis included in the thesis chapter, the source code provided [in this repository](https://github.com/damiancclarke/PhD/tree/master/twins/source) should be run.  Specific instructions by operating system are provided below.

### The Morning After Pill in Chile
The code and data to reproduce this chapter is available in the following [folder](https://github.com/damiancclarke/PhD/tree/master/planB/source).  In order to replicate this code, R and Stata are required.  The full history of this source code can be found in the following [repository](https://github.com/damiancclarke/morning-after-pill), where all prior versions of code are available for browsing.

### Difference-in-differences in the Presence of Spillovers
Replicating the code for this chapter requires R, Python and Stata.  Particular instructions by operating system are provided below.  The entire history of code can be explored as described above, in the following [folder](https://github.com/damiancclarke/spillovers/).  The final files used for the thesis version of this paper are available in the [relevant](https://github.com/damiancclarke/PhD/tree/master/spillovers/source) subdirectory of this repository.
***



<a name="unix" />
## Replicating the thesis on Unix systems

On a Unix machine, this paper can be entirely reproduced by typing the following two lines at the command line: 

```Shell
git clone https://github.com/damiancclarke/phd.git 
make
```

This will run the entire set of analysis code contained in the [Source](https://github.com/damiancclarke/morning-after-pill/tree/master/Source) file, and then compile the final pdf document using the results produced by these scripts.  In order to run all the code, it is assumed that you have git, make, R, LaTeX, Python and Stata installed.  If this is not the case, the first five of these can be installed for free at the command line (on Ubuntu) by typing:

```Shell
sudo apt-get install r-base r-base-dev texlive-full git
```

Stata, unfortunately, is not free software.  If you do not have access to Stata, you can replace the line which says `make` above with `make nostata`.   This will allow you to replicate the entire thesis, with the exception of the Stata code.  Nevertheless, all Stata code can be examined on any computer, and run seperately on a computer which does have access to Stata. 
***



<a name="windows" />
## Replicating the thesis on Windows

For Windows users who have git and make installed (or who wish to download [git](https://git-scm.com/download/win) and [make](http://gnuwin32.sourceforge.net/packages/make.htm)), similar steps to the <a href="#unix">Unix</a> directions can be followed using the Windows command prompt.  However, it is likely easier to follow the steps below:

1. Download the full zipped folder located on the web at ftp://107.182.225.151/PhD
1. Open this file, and double click on the file `replicate.bat`

This .bat (batch) file simply runs all the source code to produce tables and figures for each chapter, and then, once these have been produced, compiles the final LaTeX file to create the thesis document (Thesis.pdf).

In order to run all the code, it is assumed that you have R, LaTeX, Python (any version 2.x) and Stata installed on Windows.  If this is not the case, [R](https://cran.r-project.org/bin/windows/base/), [LaTeX](http://www.tug.org/protext/), and [Python](https://www.python.org/downloads/) can be installed for free at the hyperlinks provided here.  Stata, unfortunately, is not free software.  If you do not have access to Stata, rather than clicking on `replicate.bat` in point 2 above, click on `replicateNoStata.bat`.   This will allow you to replicate the entire thesis, however will not run the Stata code provided.  Nevertheless, all Stata code can be examined on any computer, and run seperately on a computer which does have access to Stata.
***



<a name="mac" />
## Replicating the thesis on Mac

On an OS-X operating system, this paper can be reproduced using the terminal.  In order to do so, open a terminal window (located in the folder /Applications/Utilities), and type the following three lines:

```Shell
git clone https://github.com/damiancclarke/phd.git 
make
```

This will run the entire set of analysis code contained in the source file for each chapter, and then compile the final pdf document using the results produced by these scripts.  In order to run all the code, it is assumed that you have [git](http://git-scm.com/download/mac), [make](https://itunes.apple.com/en/app/xcode/id497799835?mt=12), [R](https://cran.r-project.org/bin/macosx/), [LaTeX](https://tug.org/mactex/), Python and Stata installed.  If this is not the case, these must be installed.  The first four of these programs can be downloaded for free from the hyperlinks provided in the previous sentence, and Python is installed out of the box on Mac OS-X systems. Stata, unfortunately, is not free software.  If you do not have access to Stata, you can replace the line which says `make` above with `make nostata`.   This will allow you to replicate the entire thesis, with the exception of the Stata code.  Nevertheless, all Stata code can be examined on any computer, and run seperately on a computer which does have access to Stata. 
***



<a name="FTP" />
## Downloading a zip file and running by hand

If you prefer to simply download a zipped file and then run individual scripts by hand using R, Python, Stata and LaTeX, the full (zipped) file including data and code is located on the web at: [ftp://107.182.225.151/PhD](ftp://107.182.225.151/PhD).  This file should be downloaded, unzipped, and saved in an accessible place on your computer.  All relevant scripts are provided in the "source" subfolder of each chapter.  These scripts can then be run in any order depending on what tables or figures are desired.  Nothing needs to be changed in these scripts, however it is assumed that you run them from within the main project directory.  For example, if you have unzipped the file and saved it as `c/phd`, then in R, a particular script can be run as:
```R
setwd('c/phd')
source('./planB/source/birthEstimates.R')
```
or in Stata as:

```Stata
cd "c/phd"
do "./twins/source/ELPIRegs.do"
```
or in Python as:
```Shell
cd "c/phd"
python ./spillovers/source/queryDist.py
```
***