## TLDR;

The integration test data comes from a TUM Kalibr Aprilgrid dataset which is not compatible with this project's feature extractor.

## Acknowledgement 

Thank you to David Schubert, Nikolaus Demmel, Vladyslav Usenko. for their execellent work on the [The TUM VI Benchmark for Evaluating Visual-Inertial Odometry](https://cvg.cit.tum.de/data/datasets/visual-inertial-dataset) licensed under the [[Creative Commons 4.0 Attribution License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)](https://creativecommons.org/licenses/by/4.0/).


## The problem

It can be a good idea to use real data for integration and smoke testing an application. However it is often a bad idea or just not necessary to check that data directly into the repository using git lfs. Here we took a hybrid approach. 

Because the images take up a lot of space are not used for much except for feature extraction I decide to extract the features, put them into a database, and then check that database into git lfs. This keeps the images out of the repository but retains the most critical information (the extracted targets) which lets us test and debug 99% of the project. 