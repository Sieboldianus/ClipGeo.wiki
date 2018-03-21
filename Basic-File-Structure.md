### Data structure

#### Input

Data for import should be structured as follows:

* <sup>[01_Input]</sup>
    * <sup>[01_Config]</sup>  
           <sup>[sourcemapping_flickr.txt](Basic-Format-Conventions)</sup>  
           <sup>sourcemapping_myDatasource.txt</sup>  
    * <sup>[02_UserData]</sup>
       * <sup>[00_Index]</sup>  
           <sup>[UserLocationIndex.txt](Basic-Format-Conventions)</sup>  
           <sup>[UserGeocodeIndex.txt](Basic-Format-Conventions)</sup>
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

Only the first Datafolder (Datafolder01) and files settings.txt and the first datafile (datafile001.txt) are mandatory. For folders 02 to 04, the specific name of folder is important. All other folders can be named freely. Similar, for files, names of settings.txt and UserGeocodeIndex.txt (and optional UserLocationIndex.txt) are important. All other filenames will be treated as datafiles. Subfolders are generally ignored (i.e. not processed recursively).

#### Output

Output data will be saved to these folders:
   
* <sup>[01_Output]</sup>        
    * <sup>[01_ClippedData]</sup>
        * <sup>[Outputfolder01]</sup>
        * <sup>[Outputfolder02]</sup>
        * <sup>[Outputfolder03]</sup>
    * <sup>[02_MapVis]</sup>
         * <sup>MapVis01.png</sup>
         * <sup>MapVis02.png</sup>
         * <sup>MapVis03.png</sup>

 