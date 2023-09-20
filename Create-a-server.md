## Create command
The `holy server create` command has many options that give it a great deal of flexibility.

If no argument is provided, Holy will choose a random name for your server (like `cool_wozniak`).

```bash
# Random name
holy server create

# Specific name
holy server create my_server
```

## Options
```
  --os TEXT            Operating system: amazon-linux, ubuntu:22, ubuntu:20,
                       ubuntu:18, ubuntu:16, rhel:9, rhel:8, rhel:7  [default:
                       amazon-linux]
  --architecture TEXT  CPU architecture: x86_64, arm64  [default: x86_64]
  --image-id TEXT      Amazon machine image ID to use (overrides OS and
                       architecture options)
  --type TEXT          Instance type to use  [default: t2.micro; required]
  --disk-size INTEGER  Disk size in GB  [default: 8; required]
  --ports TEXT         Port numbers to open (comma seperated list)  [default:
                       22,80,443]
  --actions TEXT       Allowed actions the server can make when calling other
                       AWS services (comma seperated list e.g.
                       s3:*,logs:GetLogEvents)
  --script PATH        Path to a script file to run on the server upon
                       creation
  --iam-profile TEXT   IAM instance profile name or ARN to use (overrides
                       actions option)
  --subnet-id TEXT     A specific subnet ID to launch in
  --region TEXT        AWS region to use
  --profile TEXT       AWS profile to use
  -v, --verbose        Show verbose output
  --help               Show this message and exit.
```

### --os and --architecture
Using these values, Holy will find the latest Amazon machine image (AMI) for you. Currently supports Amazon Linux, Ubuntu and Red Hat.

### --image-id
To use a specific Amazon machine image (AMI) pass the ID here instead of using `--os` and `--architecture`. You can choose your own image or one from the [Marketplace](https://aws.amazon.com/marketplace/b/c3bc6a75-0c3a-46ce-8fdd-498b6fd88577?ref_=hmpg_categories_c3bc6a75-0c3a-46ce-8fdd-498b6fd88577&category=c3bc6a75-0c3a-46ce-8fdd-498b6fd88577).

### --type
A valid [instance type](https://aws.amazon.com/ec2/instance-types/) to control how much CPU and memory are allocated to your server.

### --disk-size
Creates a volume with the specified size (in GB) for the server to use. The volume and data will be deleted if you delete the server so make sure to create a snapsnot (backup) if required.

### --ports
Creates a security group that opens the ports to the world. If you need to restrict these ports to a certain IP address use the `holy server port` command.

### --actions
Creates an IAM role (and instance profile) to allow the server to take [actions](https://docs.aws.amazon.com/service-authorization/latest/reference/reference_policies_actions-resources-contextkeys.html) on other AWS services, through the AWS CLI or SDK. Actions are valid for ANY resource. For example if you specified `s3:PutObject` this would allow the server to write files to any S3 bucket inside your account. To be more restrictive create a custom IAM role and instance profile and pass this to the `--iam-profile` option instead. Example:

```bash
holy server create my_server --actions="s3:ListAllMyBuckets"
holy server ssh my_server
aws s3 ls

# 2023-11-23 16:26:42 my-bucket-2
# 2023-06-25 04:59:50 my-bucket-1
```

In the example above you could also use any AWS SDK to list the buckets ([see Node.js example](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/s3-example-creating-buckets.html#s3-example-creating-buckets-list-buckets)).

### --script
A script to run on creation, useful for automating tasks like installing software on the server. Scripts run as root so you do not need to put `sudo` into the commands. Example:

`install.sh`
```bash
apt update
apt install -y nodejs npm
```

Now run `holy server create --os=ubuntu:22 --script=install.sh`

### --iam-profile
If you want to use your own IAM role for the server, specify the profile name or ARN (if creating role from the AWS console the profile name is the same as the role name).

### --subnet-id
If not specified, Holy will create it's own VPC with a single subnet. Pass an ID here to use your own subnet/VPC (must be capable of assigning public IP's and DNS hostnames).

### --region
The AWS region to use, takes precedence over environment variable and AWS configuration file values.

### --profile
The AWS profile to use as specified in `~/.aws/credentials`