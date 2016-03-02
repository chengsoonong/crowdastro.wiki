# Data Requirements

You need the following four data files:
- [ATLASDR3_cmpcat_23July2015.dat.gz](ATLAS Data)
- cdfs_11JAN2014_2x2_5x5.tgz
- elais_11JAN2014_2x2_5x5.tgz
- sanitized_radio_2016-03-01.tar.gz

Extract sanitized_radio_2016-03-01.tar.gz and ATLASDR3_cmpcat_23July2015.dat.gz to data/, elais_11JAN2014_2x2_5x5.tgz to data/elais, and cdfs_11JAN2014_2x2_5x5.tgz to data/cdfs.

With a MongoDB server running, run mongo_load_json.sh or mongo_load_json.bat to load the sanitised radio data into the `radio` MongoDB database. You will now be able to access the collections `radio.radio_classifications`, `radio.radio_groups`, and `radio.radio_subjects`.