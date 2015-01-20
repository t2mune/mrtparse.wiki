You can output the following data of a MRT format file.  
* The data for the interval of the specified seconds from the specified start time to the specified end time.  
* The data from the specified start time to the specified end time.  
* The data for the interval of the specified seconds.  

## How to output the data for the interval of the specified seconds from the specified start time to the specified end time.
### USAGE
```
$ slice.py -s 'START_TIME' -e 'END_TIME' -i INTERVAL -f <path to the file>
```
### EXAMPLE
```
$ slice.py -s '2014-08-11 03:46:40' -e '2014-08-11 03:46:50' -i 2 -f latest-update.gz
$ ls
latest-update.gz-20140811-034640
latest-update.gz-20140811-034642
latest-update.gz-20140811-034644
latest-update.gz-20140811-034646
latest-update.gz-20140811-034648
```

## How to output the data for the interval of the specified seconds from the specified start time to the specified end time.
### USAGE
```
$ slice.py -s 'START_TIME' -e 'END_TIME' -f <path to the file>
```
### EXAMPLE
```
$ slice.py -s '2014-08-11 03:46:38' -e '2014-08-11 03:46:50' -f latest-update.gz
$ ls
latest-update.gz-20140811-034638
```

## How to output the data for the interval of the specified seconds.
### USAGE
```
$ slice.py -i INTERVAL -f <path to the file>
```
### EXAMPLE
```
$ slice.py -i 30 -f latest-update.gz
$ ls
latest-update.gz-20140811-034500	
latest-update.gz-20140811-034530	
latest-update.gz-20140811-034600	
latest-update.gz-20140811-034630	
latest-update.gz-20140811-034700
latest-update.gz-20140811-034730
latest-update.gz-20140811-034800
latest-update.gz-20140811-034830
latest-update.gz-20140811-034900
latest-update.gz-20140811-034930
```