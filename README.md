TEMPEST DASH
This is code for a personalized Tempest Weather dashboard in Power BI.
It uses python to make API calls and load to AWS.
The first available reading for the station is Monday, May 8, 2023.

## Packaging the Lambda

`tempest_lambda/` holds `lambda_function.py` and `requirements.txt`. The installed packages it needs are not in git. To build the upload zip:

    cd tempest_lambda
    pip install -r requirements.txt -t .
    zip -r ../tempest_lambda.zip .

Then upload `tempest_lambda.zip` in the Lambda console with **Upload from > .zip file**.
