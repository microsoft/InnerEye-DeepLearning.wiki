If you see an error message like `sitk::ERROR: Unable to determine ImageIO reader for ".../Tests/ML/test_data/train_and_test_data/id1_channel1.nii.gz"`, you quite likely did not set up `git lfs` correctly. 

You can double-check by trying to open the file in question, on Linux via  `cat Tests/ML/test_data/train_and_test_data/id1_channel1.nii.gz`. If that prints out a single line string, you need to install `git lfs` for your operating system, then run `git lfs install` and `git lfs fetch`.
