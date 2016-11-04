<a id="top" name="top"></a>

> Although not required, we recommand you review [eawsy/aws-lambda-go][eawsy-runtime] first.

[<img src="../raw/master/_asset/arrow-up.png" align="right">](#top)
## Create a Hello World Lambda Web Application

1. Retrieve SDK.

  ```sh
  go get -u -d github.com/eawsy/aws-lambda-go-net/...
  ```

2. Create bucket.
  > Change RANDOM_SUFFIX by a custom random suffix to have a unique [S3 bucket name][aws-s3-name].

  ```sh
  aws s3 mb s3://hello-world-lwa-[RANDOM_SUFFIX]
  ```

3. Create project.

  ```sh
  mkdir hello-world-lwa
  cd hello-world-lwa
  ```

4. Create application.

  > You MUST run the server in a goroutine in the init function. The reason comes from the way 
    [we support Go](https://github.com/eawsy/aws-lambda-go) on AWS Lambda. Roughly speaking, the build process 
    generates a C shared library and as stated in the [Go design document](https://golang.org/s/execmodes), the main 
    function is mandatory and must be empty.

  ```go
  package main

  import (
    "net/http"

    "github.com/eawsy/aws-lambda-go-net/service/lambda/runtime/net"
  )

  func handle(w http.ResponseWriter, r *http.Request) {
    w.Write([]byte("Hello, World!"))
  }

  func init() {
    go http.Serve(net.Listener(), http.HandlerFunc(handle))
  }

  func main() {}
  ```

5. Create package.

  > For step by step instructions on how to build and package a Lambda function in Go, see 
    [Deployment Package][eawsy-runtime-pack] on [eawsy/aws-lambda-go][eawsy-runtime].

  ```sh
  docker run --rm -v $GOPATH:/go -v $PWD:/tmp eawsy/aws-lambda-go
  ```

6. Upload package.

  > Change RANDOM_SUFFIX by the one used in step 1.

  ```sh
  aws s3 cp handler.zip s3://hello-world-lwa-[RANDOM_SUFFIX]
  ```

[<img src="../raw/master/_asset/arrow-up.png" align="right">](#top)
## Create an API Gateway Endpoint

  > For the sake of simplicity we use [AWS CloudFormation][aws-cfn-home] to create and wire the API Gateway Endpoint with 
    the Lambda Web Application.

1. Download CloudFormation template.

  ```sh
  curl -L https://github.com/eawsy/aws-lambda-go-net/raw/master/_asset/start.yaml -o start.yaml
  ```

2. Launch stack.
  
  > Change RANDOM_SUFFIX by the one used in step 1 of the above section.

  ```sh
  aws cloudformation create-stack \
    --stack-name hello-world-lwa \
    --template-body file://start.yaml \
    --capabilities CAPABILITY_IAM \
    --parameters \
      ParameterKey=S3Bucket,ParameterValue=hello-world-lwa-[RANDOM_SUFFIX]; \
  aws cloudformation wait stack-create-complete \
    --stack-name hello-world-lwa
  ```

  Wait a few minutes, please!

3. Describe stack.

  ```sh
  aws cloudformation describe-stacks \
    --stack-name hello-world-lwa
  ```
  ```js
  "Stacks": [
    {
      //...
      "Outputs": [
        {
          "OutputKey": "LWAAPIURL", 
          "OutputValue": "https://API_ID.execute-api.AWS_REGION.amazonaws.com/stage/"
        }
      ]
      // ...
    }
  ]
  ```
  
4. Open the output link!


[eawsy-runtime]: https://github.com/eawsy/aws-lambda-go
[eawsy-runtime-pack]: https://github.com/eawsy/aws-lambda-go/wiki/Deployment%20Package
[aws-cfn-home]: https://aws.amazon.com/cloudformation/
[aws-s3-name]: http://docs.aws.amazon.com/AmazonS3/latest/dev/BucketRestrictions.html#bucketnamingrules
