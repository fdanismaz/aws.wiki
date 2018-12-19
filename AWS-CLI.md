The AWS CLI is a command line tool where you can manage your AWS. 

# Configuration
To configure your AWS CLI installation, run the following command:

```
$ aws configure
AWS Access Key Id [None]: ...
AWS Secret Access Key [None]: ...
Default region name [None]: eu-west-1
Default output format [None]: json
```

You can make multiple configurations for your different AWS accounts via profiles.
```
$ aws configure --profile myname
AWS Access Key Id [None]: ...
AWS Secret Access Key [None]: ...
Default region name [None]: eu-west-2
Default output format [None]: json
```

After setting your AWS CLI configurations, now you can run AWS commands like:
```
$aws s3 ls
$aws s3 ls --profile myname
```

# Using AWS CLI Configuration in Java
`ProfileCredentialsProvider` can be used for AWS authentication like the following:
```
AmazonS3 s3Client = AmazonS3ClientBuilder.standard()
                .withRegion("eu-west-1")
                .withCredentials(new ProfileCredentialsProvider("myname"))
                .build();
```
If you don't provide any value for the profile parameter to the `ProfileCredentialsProvider` it will use the default configuration (the configuration that you make with the `aws configure` command without any parameter)