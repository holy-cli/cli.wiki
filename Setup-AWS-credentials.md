## Setup
To run Holy commands, you will need to have credentials to your AWS account set. Holy will look for credentials the same way as the AWS CLI or SDK does (e.g. inside [~/.aws/credentials file](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html) or as [environment variables](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-envvars.html)).

Ensure the IAM user for those credentials has the `AdministratorAccess` permission policy attached.

[Watch our AWS setup guide →](https://youtu.be/5fGvWRDhGTM)

## Using profiles
You can specify a profile to use when running Holy commands:

`~/.aws/credentials`
```
[foo]
aws_access_key_id = xxx
aws_secret_access_key = xxx
```

`~/.aws/config`
```
[profile foo]
region = us-east-1
```

Now run `holy server create --profile=foo`.

You can also set an environment variable `export AWS_PROFILE=foo` and then you do not need to pass the `--profile` option.