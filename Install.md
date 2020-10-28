# Install


```sh
gem install bio-polyploid-tools
```
You need to have in your ```$PATH``` the following programs:

* [MAFFT](http://mafft.cbrc.jp/alignment/software/)
* [primer3](http://primer3.sourceforge.net/releases.php)
* [exonerate](http://www.ebi.ac.uk/~guy/exonerate/) 
* [blast](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE%3DBlastDocs&DOC_TYPE%3DDownload)



## System dependencies

PolyMarker is developed and tested in MacOS and Linux systems. If you use windows, try using the [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10). On ubuntu, the following commonly installed libraries:

```sh
sudo apt install zlib1g-dev
sudo apt install libncurses5-dev
sudo apt install libtinfo-dev 
sudo apt install exonerate  
```



## Supperted Ruby versions

The code was originally developed on ruby 2.1, 2.3 and 2.5. Only officially supported ruby versions are mantained. It is only actively tested in currently supported ruby versions: 
  
  * 2.3.5
  * 2.4.2
  * 2.5.*
  * 2.6.*


## Web interface

If you want to install a local PolyMarker server, go to [this](https://github.com/Uauy-Lab/bioruby-polymarker) repository. 

  