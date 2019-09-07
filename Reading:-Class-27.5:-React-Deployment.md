1. ## React Continuous Deployments with AWS CodePipeline
  * **Setting up your React Application**
    * The first step to creating our pipeline is to create the actual React application that we will be deploying.

      * ```
        $ npm install -g create-react-app
        $ create-react-app my-shiny-app
        ```
    * Let `create-react-app` do its thing and once it is done cd into the newly created app and start it up with `npm start` to check that it is working on localhost.
      * ![React App Working](https://miro.medium.com/max/2612/1*jVfJL48vIAkZkZPQbmE9Iw.png)
    * Now we can create a git repository for the source code and push it up to a github repo.

      * ```
        $ git init
        $ git add .
        $ git commit -m "Initial commit"
        $ git remote add origin git@github.com:qswitcher/my-shiny-app.git
        $ git push -u origin master
        ```

---

  * **Deployment Requirements**
    * Before we start implementing our pipeline, we need to list out the requirements of our pipeline and what we will need it to do.
      * **Git push triggering:** Start a build whenever we push new commits to our repository.
      * **npm build:** We need a node environment that can run the create-react-app build script to generate the js, html, and css files for our application.
      * **S3:** We need a place to actually store and host the files. For AWS we will use the Simple Store Service (S3).
      * **A CDN:** Though it is possible to serve files directly from S3, a much more performant solution will be to serve the files from a Content Delivery Network, which in our case will be CloudFront.

---

  * **CloudFormation**
    * Infrastructure as Code (IaC) provides a means to provision infrastructure through the use of machine-readable configuration files. In the case of CloudFormation these are YAML files that you upload to CloudFormation. IaC systems provide many benefits such as:
      * Ability to quickly duplicate your infrastructure for deployment into testing and staging environments or into different AWS regions
      * Ability to templatize your stack to allow for standardization of your applications and easier reuse
      * Ability to track changes by storing your configuration file in source control

---

  * **Adding the first resource to our template**
    * The first draft of our CloudFormation template will just consist of the S3 bucket we will need to host our application.

      * ```
        AWSTemplateFormatVersion: 2010-09-09
        Resources:
          DeployBucket:
            Type: 'AWS::S3::Bucket'
            Properties:
              WebsiteConfiguration:
                IndexDocument: index.html
        ```
    * In our template, we create an S3 bucket which we will name “DeployBucket” and configure it for static website hosting.
    * At this point we could just upload our files to this bucket and serve the content directly from the bucket at the S3 website URL <bucket-name>.s3-website-<AWS-region>.amazonaws.com. However any actual production would want to use a CDN to minimize page load times.

---

  * **CloudFront**
    * To meet the CDN requirement we will use Amazon’s CDN, CloudFront. Even if you think you don’t need a CDN for your website, CloudFront is still useful if you want to configure your site to use SSL.
    * We can use CloudFront and configure it to serve files from our S3 bucket by creating another resource config YAML object under `Resources`:

      * ```
        AWSTemplateFormatVersion: 2010-09-09
        Resources:
          DeployBucket:
            Type: 'AWS::S3::Bucket'
            Properties:
              # Technically we don't need the S3 bucket configured
              # as a website, but I included it for the sake of completion.
              WebsiteConfiguration:
                IndexDocument: index.html
          Distribution:
            Type: "AWS::CloudFront::Distribution"
            Properties:
              DistributionConfig:
                Origins:
                  - 
                    # Use the DeployBucket as the CDN origin
                    DomainName: !GetAtt DeployBucket.DomainName
                    Id: !Ref DeployBucket
                    S3OriginConfig:
                      OriginAccessIdentity: ''
                DefaultRootObject: index.html
                Enabled: true
                # Configure the caching behavior for our CDN
                DefaultCacheBehavior: 
                  MinTTL: 86400  # 1 day
                  MaxTTL: 31536000  # 1 year
                  ForwardedValues: 
                    QueryString: true
                  TargetOriginId: !Ref DeployBucket
                  ViewerProtocolPolicy: "redirect-to-https"   # we want to force HTTPS
        ```
    * In our config we have configured a single CloudFront distribution to use our DeployBucket as an origin. Once we put our assets in the S3 bucket, CloudFront will automatically pull requested files from the bucket when they’re requested and cache the files in the CloudFront network.
      * It is important that we configure reasonable cache settings to avoid excessive data transfer between our S3 bucket and CloudFront since AWS charges traffic between S3 and CloudFront.
    * With our S3 and CloudFront distribution configured, now we just need a way to get our React files into the S3 bucket.

---

  * **CodeBuild**
    * To run the React npm build script we need a node environment with npm installed. For this we will use **CodeBuild**.
      * Is a build service that provides build environments for all of the major programming languages and frameworks such as NodeJS. Configuring CodeBuild is similar to CloudFormation, all you need is a YAML file which CodeBuild refers to as a build spec file.
        * ```
          version: 0.1
          phases:
            pre_build:
              commands:
                - echo Installing source NPM dependencies...
                - npm install
            build:
              commands:
                - echo Build started on `date`
                - npm run build
            post_build:
              commands:
                # copy the contents of /build to S3
                - aws s3 cp --recursive --acl public-read ./build s3://${DeployBucket}/ 
                # set the cache-control headers for service-worker.js to prevent
                # browser caching
                - >
                  aws s3 cp --acl public-read 
                  --cache-control="max-age=0, no-cache, no-store, must-revalidate" 
                  ./build/service-worker.js s3://${DeployBucket}/
                # set the cache-control headers for index.html to prevent
                # browser caching
                - >
                  aws s3 cp --acl public-read 
                  --cache-control="max-age=0, no-cache, no-store, must-revalidate" 
                  ./build/index.html s3://${DeployBucket}/
                # invalidate the CloudFront cache for index.html and service-worker.js
                # to force CloudFront to update its edge locations with the new versions
                - >
                  aws cloudfront create-invalidation --distribution-id ${Distribution} 
                  --paths /index.html /service-worker.js
          artifacts:
            files:
              - '**/*'
            base-directory: build
          ```
    * The build steps are broken up into 3 phases
      * **pre-build** which installs npm dependencies
      * **build** where we run npm run build
      * **post-build** which copies over the build artifacts to S3
    * With our CodeBuild build YAML in hand, we just need to set up our CodeBuild configuration in our CloudFormation template

      * ```
          CodeBuild:
          Type: 'AWS::CodeBuild::Project'
          Properties:
            Name: !Sub ${AWS::StackName}-CodeBuild
            ServiceRole: !GetAtt CodeBuildRole.Arn
            Artifacts:
              # The downloaded source code for the build will come from 
        CodePipeline
              Type: CODEPIPELINE
              Name: MyProject
            Source: 
              Type: CODEPIPELINE
            Environment:
              # Linux container with node installed
              ComputeType: BUILD_GENERAL1_SMALL
              Type: LINUX_CONTAINER
              Image: "aws/codebuild/nodejs:8.11.0"
            Source:
              Type: CODEPIPELINE
              BuildSpec: !Sub |
                version: 0.1
                phases:
                  pre_build:
                    commands:
                      - echo Installing source NPM dependencies...
                      - npm install
                  build:
                    commands:
                      - echo Build started on `date`
                      - npm run build
                  post_build:
                    commands:
                      # copy the contents of /build to S3
                      - aws s3 cp --recursive --acl public-read ./build         s3://${DeployBucket}/ 
                      # set the cache-control headers for service-worker.js to prevent
                      # browser caching
                      - >
                        aws s3 cp --acl public-read 
                        --cache-control="max-age=0, no-cache, no-store, must-revalidate" 
                        ./build/service-worker.js s3://${DeployBucket}/
                      # set the cache-control headers for index.html to prevent
                      # browser caching
                      - >
                        aws s3 cp --acl public-read 
                        --cache-control="max-age=0, no-cache, no-store, must-revalidate" 
                        ./build/index.html s3://${DeployBucket}/
                      # invalidate the CloudFront cache for index.html and service-worker.js
                      # to force CloudFront to update its edge locations with the new versions
                      - >
                        aws cloudfront create-invalidation --distribution-id ${Distribution} 
                        --paths /index.html /service-worker.js
                artifacts:
                  files:
                    - '**/*'
                  base-directory: build
        # IAM role that allows CodeBuild to interact with S3, CloudWatch, and                         CloudFront
        CodeBuildRole:
          Type: AWS::IAM::Role
          Properties:
            AssumeRolePolicyDocument:
              Version: "2012-10-17"
              Statement:
                - 
                  Effect: Allow
                  Principal:
                    Service:
                      - "codebuild.amazonaws.com"
                  Action:
                    - "sts:AssumeRole"
            Path: /service-role/
            Policies:
              - PolicyName: root
                PolicyDocument:
                  Version: "2012-10-17"
                  Statement: 
                    - 
                      Effect: Allow
                      Action:
                        - "s3:GetObject"
                        - "s3:GetObjectVersion"
                        - "s3:GetBucketVersioning"
                        - "s3:PutObject"
                      Resource: 
                        - !GetAtt PipelineBucket.Arn
                        - !Join ['', [!GetAtt PipelineBucket.Arn, "/*"]]
                    - 
                      Effect: Allow
                      Action:
                        - "s3:GetObject"
                        - "s3:GetObjectVersion"
                        - "s3:GetBucketVersioning"
                        - "s3:PutObject"
                        - "s3:PutObjectAcl"
                      Resource: 
                        - !GetAtt DeployBucket.Arn
                        - !Join ['', [!GetAtt DeployBucket.Arn, "/*"]]
                    -
                      Effect: Allow
                      Action:
                        - "logs:CreateLogGroup"
                        - "logs:CreateLogStream"
                        - "logs:PutLogEvents"
                        - "cloudfront:CreateInvalidation"
                      Resource:
                        - "*"
        ```
    * 