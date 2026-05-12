## TLDR;

The integration test data comes from a TUM Kalibr Aprilgrid dataset which is not compatible with this project's feature extractor.

## The problem

It can be a good idea to use real data for integration and smoke testing an application. However it is often a bad idea or just not necessary to check that data directly into the repository using git lfs. Here we took a hybrid approach. 

Because the images take up a lot of space are not used for much except for feature extraction I decide to extract the features, put them into a database, and then check that database into git lfs. This keeps the images out of the repository but retains the most critical information, letting us test and debug 99% of the project. 

There was another even more important problem with the images from the TUM dataset, and that is the dataset used the Kalibr compatible Aprilgrid which we do no support. Therefore what I did was run the images through the Kalibr feature extractor and saved the extracted targets. These are the data which are inside the checked in test database.

## The effect

In the integration and smoke testing we still want to be able to run the entire calibration workflow from start to finish. The problem is is that the image's are of a incompatible Kalibr Aprilgrid so that can't work right? Well no, it can with some hacking :)

The test database already has the extracted targets in it so we just need to trick the application into thinking has a cache hit for the feature extraction. This is done by writing a cache key into the feature extraction step in the database. Unfortunately the only way to get the cache key value is to run the program once, let it fail and print out the value, and then write this key to the database using a script. 

## The implementation

As of 12.05.2026 you can take a look at the `test-data-stage` to see how three different input datasets are downloaded/formatted (i.e. the images) and then a database is made for each one with a corresponding feature extraction cache key which is then written to the respective database. 
 
## Acknowledgement 

Thank you to David Schubert, Nikolaus Demmel, Vladyslav Usenko. for their execellent work on the [The TUM VI Benchmark for Evaluating Visual-Inertial Odometry](https://cvg.cit.tum.de/data/datasets/visual-inertial-dataset) licensed under the [Creative Commons 4.0 Attribution License](https://creativecommons.org/licenses/by/4.0/)](https://creativecommons.org/licenses/by/4.0/).