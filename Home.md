Welcome to the labtools wiki!

Since Google Drive has unlimited storage, it makes sense to store a copy of all lab data on my Google Drive account.  

For this to work out, I need to be able to pull data from google drive to:

local lab machine: euler, taylor
accent machine: placentia
google compute cloud
amazon web services

replication to other google drive accounts or other locations.

I also need to be able to access all of the meta data associated with the data so that it can be searched.  This can either be a centralized database or a local database.  If local, the database needs to be rebuilt as needed.  Makes sense to use and ORM or something to get at this.

I've tried a SQL database before. The issue here was that too many numeric id were required.  Made it difficult to understand how the data was interrelated. Also, if the database went down, all work flows cease to work. 

projects Project -- a set of experiments
  - name
  - description
  - projectparameters, dictionary
  - start
  - finish
experiments Experiment -- a particular configuration of a project
  - project
  - experimentparameters, dictionary
  - start
  - finish
trials Trial -- a run, iteration, parameters of an experiment
  - experiment
  - trial parameters
  - datetime start
  - datetime finish
videos Video -- digital video
  - trial
  - file location
  - datetime
  - world grid, pixel to real world mapping
  - format
  - frames
  - size
traverses Traverse -- Stratification data as part of an experiment
  - experiment
  - file location
  - calibration data
calibrations ConductivityCalibration -- calibration data for a given traverse
  - datetime
  - file location

After reading about MongoDB for a bit, I want to try organizing this data as a document collection.  In this situation, each document corresponds to an 'experiment'.  That's it.  Trials, videos, calibrations, traverses belong to an experiment.  While there could be a collection of 'projects', for now we can just had a identifier to a project name.

Density (salinity, temperature) vertical profile data.  

1. Acquire profile  "./profile"
2. Calibration
3. Reports
4. curve fitting
5. Estimation of buoyancy frequency
6. Depth
7. Surface
8. Horizontal Position
9. date time
10. Tank
11. instrument
12. solve mode decomposition


