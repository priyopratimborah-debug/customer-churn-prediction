# Dataset setup

The original dataset is deliberately not included because its exact provenance and redistribution permission have not been confirmed.

Place your authorized copy of `customer_churn_dataset-testing-master.csv.zip` in this directory. Do not unzip it; pandas reads the CSV directly from the ZIP.

The supplied ZIP contains one CSV, with 64,374 rows and 12 columns. SHA-256 of the uploaded ZIP (optional integrity check): `4f5c1143064631a7b84a37f2bdf6cc47325770a1e3af3caec2bceafba47ee9b0`.

A possible source is [Customer Churn Dataset by Muhammad Shahid Azeem on Kaggle](https://www.kaggle.com/datasets/muhammadshahidazeem/customer-churn-dataset). The matching filename and reported row count suggest a connection, but they do not establish the original source or permissions of this copy. Confirm the dataset page, version, license and privacy conditions before redistribution. The ZIP itself contains no license or documentation. The filename indicates a possible dedicated testing partition; the notebook instead performs an internal 80/20 split of this file.
