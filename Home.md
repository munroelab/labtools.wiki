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
