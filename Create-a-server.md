## Create command
The `holy server create` command has many options that give it a great deal of flexibility.

If no argument is provided, Holy will choose a random name for your server (like `cool_wozniak`).

```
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