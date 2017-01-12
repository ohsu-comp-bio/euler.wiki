
## /api endpoint identification

In this instance, we have a service call that is returning an error to the browser.
Bring up developer tools -> network to identify the endpoint

![image](https://cloud.githubusercontent.com/assets/47808/21907838/26c80764-d8c6-11e6-93f5-fbd6e79b4ab9.png)


## capture exact url, header and response

![image](https://cloud.githubusercontent.com/assets/47808/21907891/5c948fb6-d8c6-11e6-8e25-a273aef49b61.png)

![image](https://cloud.githubusercontent.com/assets/47808/21907915/84d23cbc-d8c6-11e6-8bdb-5209e54943b2.png)

## clarify url, request and response

For example, decode the urlencoding.

![image](https://cloud.githubusercontent.com/assets/47808/21907941/9ee83c3c-d8c6-11e6-8394-95773d85294f.png)


## write a test, run the test to ensure same result

In this case, in services/api/tests/integration/proxy_tests.py

![image](https://cloud.githubusercontent.com/assets/47808/21907993/dc9408ae-d8c6-11e6-9de2-48d2c43ea081.png)

![image](https://cloud.githubusercontent.com/assets/47808/21908084/38ff4c66-d8c7-11e6-965d-2cbba016ca59.png)


## fix the code

![image](https://cloud.githubusercontent.com/assets/47808/21908102/4c19a1e8-d8c7-11e6-9fcd-fdcd75b8c004.png)

## run test

you will need a bash session in the container running the api

![image](https://cloud.githubusercontent.com/assets/47808/21908135/6b180b70-d8c7-11e6-80be-897f78915cf1.png)

## re-run all tests to ensure 100% coverage, and flake8 conformance



![image](https://cloud.githubusercontent.com/assets/47808/21908188/98524524-d8c7-11e6-9885-1d6dc9b8eae5.png)



