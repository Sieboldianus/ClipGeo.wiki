### Data structure
Data for import should be structured as follows:

* <sup>[Datafolder]</sup>
    * <sup>[01_DataSetHistory]</sup>
    * <sup>[02_UserData]</sup>
       * <sup>[00_Index]</sup>  
           <sup>[UserLocationIndex.txt](Basic-Format-Conventions)</sup>  
           <sup>[UserGeocodeIndex.txt](Basic-Format-Conventions)</sup>
    * <sup>[03_ClippedData]</sup>
        * <sup>[Outputfolder01]</sup>
        * <sup>[Outputfolder02]</sup>
        * <sup>[Outputfolder03]</sup>
    * <sup>[04_MapVis]</sup>
         * <sup>MapVis01.png</sup>
         * <sup>MapVis02.png</sup>
         * <sup>MapVis03.png</sup>
    * <sup>[Datafolder01]</sup>
         * <sup>[settings.txt](Basic-Format-Conventions)</sup>
         * <sup>[datafile001.txt](Basic-Format-Conventions)</sup>
         * <sup>datafile002.txt</sup>
         * <sup>datafile003.txt</sup>
         * <sup>datafileXXX.txt</sup>
         * ...
    * <sup>[Datafolder02]</sup>
         * <sup>[settings.txt](Basic-Format-Conventions)</sup>
         * <sup>[datafile001.txt](Basic-Format-Conventions)</sup>
         * <sup>datafile002.txt</sup>
         * <sup>datafile003.txt</sup>
    * <sup>[DatafolderXX]</sup>
         * <sup>...</sup>

Whereras only the first Datafolder (Datafolder01) and files settings.txt and the first datafile (datafile001.txt) are mandatory. For folders 02 to 04, the specific name of folder is important. All other folders can be named freely. Similar, for files, names of settings.txt and UserGeocodeIndex.txt (and optional UserLocationIndex.txt) are important. All other filenames will be treated as datafiles. Subfolders are generally ignored (i.e. not processed recursively).