# Reading

[Bandit-Based Task Assignment for Heterogeneous Crowdsourcing](http://www.ms.k.u-tokyo.ac.jp/2015/BBTA.pdf)

# Data Requirements

You need the following four data files:
- [ATLASDR3_cmpcat_23July2015.dat.gz](ATLAS Data)
- cdfs_11JAN2014_2x2_5x5.tgz
- elais_11JAN2014_2x2_5x5.tgz
- sanitized_radio_2016-03-01.tar.gz

Extract sanitized_radio_2016-03-01.tar.gz and ATLASDR3_cmpcat_23July2015.dat.gz to data/, elais_11JAN2014_2x2_5x5.tgz to data/elais, and cdfs_11JAN2014_2x2_5x5.tgz to data/cdfs.

With a MongoDB server running, run mongo_load_json.sh or mongo_load_json.bat to load the sanitised radio data into the `radio` MongoDB database. You will now be able to access the collections `radio.radio_classifications`, `radio.radio_groups`, and `radio.radio_subjects`.


# Matthew's project plan
- 17 April 
  - Finish writing lit review (pushed forward)
  - Write observations, e.g. majority vote for current labels (ongoing)
  - <s>Document label construction, and save label file</s>
- 1 May
  - <s>Use SWIRE colour, and other metadata as features</s>
  - <s>Use SWIRE for potential hosts</s>
  - Understand CNN features with help from computer vision researchers, <s>follow keras tutorial architecture</s>
  - Make a list of weaknesses of literature methods
- 15 May
  - Make a package
  - Decide on extensions/new methods
  - Show results using Yan et. al. 2011
  - Finish a 1 semester research project
- 29 May 
  - Show something to Julie
  - Preliminary results on active learning

[Questions to Julie](astro-questions)