## TLDR;

The integration test data comes from a TUM Kalibr Aprilgrid dataset which is not compatible with this project's feature extractor.

## The problem

It can be a good idea to use real data for integration and smoke testing an application. However it is often a bad idea or just not necessary to check that data directly into the repository using git lfs. Here we took a hybrid approach. 

Because the images take up a lot of space are not used for much except for feature extraction I decide to extract the features, put them into a datatbase, and then check that database into git lfs. This keeps the images out of the repository but retains the most critical information (the extracted targets) which lets us test and debug 99% of the project. 