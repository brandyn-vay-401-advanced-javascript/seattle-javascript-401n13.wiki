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