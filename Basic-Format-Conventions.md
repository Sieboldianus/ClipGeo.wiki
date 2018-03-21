### settings.txt
In each datafolder, a settings.txt should be present that contains some basic metadata about the data such as the spatial extent (boundary) or total quantity.
Settings are structured by the name, followed by a colon and a single space and the content:
`profilename: Area01`

A settingsfile could look like this:
```
profilename: AC_S2E1
sourcetype: flickr
bottomlat: 18.0675865620531
leftlong: -13.7887118444338
toplat: 39.6658587002821
rightlong: 6.45966828515584
querytype: upload_time
minuploaddate: 1/1/2007
maxuploaddate: 1/1/2017
maxperfile: 50000
```

Currently, only the following settings are mandatory:

* profilename (e.g. 'Area01', can be empty)  
* bottomlat (e.g. '18.067')
* leftlong (e.g. '-13.788')
* toplat (e.g. '39.665')
* rightlong (e.g. '6.459')
* querytype (either 'upload_time' or 'date_taken')
    * minuploaddate (e.g. '1/1/2007')
	* maxuploaddate (e.g. 1/1/2015)  
	or  
	* mintakendate (e.g. '1/1/2007')
	* maxtakendate (e.g. 1/1/2015

**Profilename** is used to display names for each dataextent on the map. **Bottomlat, leftlong, toplat, rightlong** contain information on the spatial boundary of all points in all datafiles in each folder. The tool uses this information to exclude extents (i.e. datafolders), if they do not intersect with the selection area.
**Querytype, minuploaddate, maxuploaddate, mintakendate, maxtakendate** timespan of the data. **Maxperfile** maximum number of entries (= lines) in each datafile. If this number is present in the filename of datafiles, the tool builts an estimate of the total available data in the database.

## Sourcetype

The line `sourcetype: flickr` refers to a file `\01_Input\01_Config\sourcemapping_flickr.txt` (replace Flickr with your own data-label).

**sourcemapping_flickr.txt** can look like this:

* name: flickr
* fileExtension: txt
* delimiter: ,
* arraySeparator: ;
* DateTimeFormat: M/dd/yyyy HH:mm:ss
* nonQuotedColumns: 13
* post_guid_colNr: 5
* post_guid_colName: PhotoID
* latitude_colNr: 1
* latitude_colName: Latitude
* longitude_colNr: 2
* longitude_colName: Longitude
* user_guid_colNr: 7
* user_guid_colName: UserID
* username_colNr: 6
* username_colName: Owner
* post_publish_date_colNr: 9
* post_publish_date_colName: UploadDate
* tags_colNr: 11
* tags_colName: Tags
* post_view_count_colNr: 10
* post_view_count_colName: Views
* post_title_colNr: 3
* post_title_colName: NAME
* post_create_date_colNr: 8
* post_create_date_colName: DateTaken
* post_thumbnail_url_colNr: 4
* post_thumbnail_url_colName: URL

This list specifies the structure and format of your CSV files.

### datafileXXX.txt
* File name conventions:
	* if you want to include total number of entries per file for overall startistics, either use 'maxperfile' as part of your datafilename (e.g. mydatafile_50000_AreaXYZ.txt) or separate nameparts by '_' and use the last but one part for providing a datacount (e.g. mydatafile_4679_AreaXYZ.txt)
	* in the above examples, the system is actually a bit redundant, since maxperfile isn't really necessary anymore
	* don't use filenames for datafiles that contains 'settings' or start with 'log'; files named 'GridCoordinates.txt' will be ignored
* Content conventions:
    * UTF-8 formatted
	* comma separated
	* in entries, all commas are replaced by semicolon
	* the first line should include the following headers: **ID,Latitude,Longitude,NAME,URL,PhotoID,Owner,UserID,DateTaken,UploadDate,Views,Tags,MTags**
		* this list is currently optimized for the Flickr data
	* all of the following lines each contain information on a single coordinate:
		* `5,30.689483,-6.262623,Title of the picture,https://linkto.com/onlineimage.jpg,3385943542,Photographername,UserID,2/17/2009 15:53:14,3/25/2009 20:35:15,132,;africa;stone;mountains;nature;rock;valley;landscape;,geo:lat=3068948200 geo:lon=626262200`
		* ID (e.g. 5) is a continous growing number of type Long for each datafile
		* Latitude & Longitude are the coordinates in Decimal degrees/ WGS1984 projection
		* NAME is a bit misleading and refers to the title of the image
		* URL is a direct link to an online image, which will be used for displaying a preview image when Photocollection-feature is used
		* PhotoID is used to count entries and detect duplicates
		* UserID is used to count photographers
		* DateTaken and UploadDate can be used to clip data between temporal extents, the format is month/day/year hour:minute:second
		* Views also only relevant for statistics
		* Tags contain a list of tags, separated by semicolon

### UserGeocodeIndex.txt

### UserLocationIndex.txt

