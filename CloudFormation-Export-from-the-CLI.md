To quickly create a CloudFormation export, create a simple stack `exporter.CloudFormation.yaml`:

```
AWSTemplateFormatVersion: "2010-09-09"
Parameters:
  Name:
    Type: String
    Description: "The name of the export"
  Value:
    Type: String
    Description: "The value of the export"

Description: "Exports ${value} as $name}"

# https://stackoverflow.com/questions/62990653/create-cloudformation-stack-without-resources
Resources:
  NullResource:
    Type: AWS::CloudFormation::WaitConditionHandle

Outputs:
  IntegrationID:
    Description: "A value exported from the shell"
    Value: !Sub ${Value}
    Export:
      Name: !Sub ${Name}
```

and execute

```
aws cloudformation deploy \
    --parameter-overrides "Name=exportName" "Value=exportedValue" \
    --stack-name "exporter" --template-file "exporter.cfn.yaml"
```