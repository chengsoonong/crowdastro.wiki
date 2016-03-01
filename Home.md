Welcome to the crowdastro wiki!

### Data Set #1: Australian Telescope Large Area Survey (ATLAS)

A detailed description of the ATLAS survey can be found in [Franzen et al. (2015)](http://adsabs.harvard.edu/abs/2015MNRAS.453.4020F).  There are two ATLAS fields: (1) Chandra Deep Field South (CDFS); and (2) European Large Area ISO survey South 1 (ELAIS S1).  The data for both fields are contained in one ASCII file (ATLASDR3_cmpcat_23July2013.dat).  The key columns for this project are:

(1) ID: radio source identifier (NOTE: this will be different from the FITS images - results from timing of projects)

(3) RA: right ascension of radio subject in hh:mm:ss.ss

(4) DEC: declination of radio subject in dd:mm:ss.s

(9) rms: the background level of the radio image.  This value was used to calculate the contours in the RGZ overlay.

(12) Sp: peak flux of the radio subject - or the island

In the ID column you will see that there may be some names with a C# after them (i.e., EI0011C1 and EI0011C2).  These have been classified by astronomers to be components of one radio subject with one host galaxy.