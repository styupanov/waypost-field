# Executed read-only AWS commands

Account <aws-account-id>; inspection on 2026-09-07. These are records, not a script to run.
No secret-value, subscription-list, mutation, execution or task-launch commands were run.
ECR policy/lifecycle queries returned the corresponding NotFound exceptions.

```powershell
aws sts get-caller-identity --profile <your-sso-profile> --region us-east-1 --output json
aws ecr describe-repositories --repository-names <your-sso-profile>-etl --profile <your-sso-profile> --region us-east-1 --output json
aws ecr get-repository-policy --repository-name <your-sso-profile>-etl --profile <your-sso-profile> --region us-east-1 --output json
aws ecr get-lifecycle-policy --repository-name <your-sso-profile>-etl --profile <your-sso-profile> --region us-east-1 --output json
aws ecs describe-clusters --clusters <your-sso-profile>-etl-cluster --include SETTINGS CONFIGURATIONS TAGS --profile <your-sso-profile> --region us-east-1 --output json
aws ecs describe-task-definition --task-definition <your-sso-profile>-etl --include TAGS --profile <your-sso-profile> --region us-east-1 --output json
aws stepfunctions describe-state-machine --state-machine-arn arn:aws:states:us-east-1:<aws-account-id>:stateMachine:<your-sso-profile>-etl-pipeline --profile <your-sso-profile> --region us-east-1 --output json
aws events describe-rule --name <your-sso-profile>-etl-raw-created --event-bus-name default --profile <your-sso-profile> --region us-east-1 --output json
aws events list-targets-by-rule --rule <your-sso-profile>-etl-raw-created --event-bus-name default --profile <your-sso-profile> --region us-east-1 --output json
aws logs describe-log-groups --log-group-name-prefix /ecs/<your-sso-profile>-etl --profile <your-sso-profile> --region us-east-1 --output json
aws cloudwatch describe-alarms --alarm-names <your-sso-profile>-etl-execution-failed --profile <your-sso-profile> --region us-east-1 --output json
aws sns get-topic-attributes --topic-arn arn:aws:sns:us-east-1:<aws-account-id>:<your-sso-profile>-etl-alerts --profile <your-sso-profile> --region us-east-1 --output json
aws iam get-role --role-name <your-sso-profile>-etl-task-role --profile <your-sso-profile> --region us-east-1 --output json
aws iam list-role-policies --role-name <your-sso-profile>-etl-task-role --profile <your-sso-profile> --region us-east-1 --output json
aws iam get-role-policy --role-name <your-sso-profile>-etl-task-role --policy-name <your-sso-profile>-etl-task-rolePolicy --profile <your-sso-profile> --region us-east-1 --output json
aws iam list-attached-role-policies --role-name <your-sso-profile>-etl-task-role --profile <your-sso-profile> --region us-east-1 --output json
aws iam get-role --role-name <your-sso-profile>-etl-execution-role --profile <your-sso-profile> --region us-east-1 --output json
aws iam list-role-policies --role-name <your-sso-profile>-etl-execution-role --profile <your-sso-profile> --region us-east-1 --output json
aws iam list-attached-role-policies --role-name <your-sso-profile>-etl-execution-role --profile <your-sso-profile> --region us-east-1 --output json
aws iam get-policy --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy --profile <your-sso-profile> --region us-east-1 --output json
aws iam get-policy-version --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy --version-id v1 --profile <your-sso-profile> --region us-east-1 --output json
aws iam get-role --role-name <your-sso-profile>-etl-stepfunctions-role --profile <your-sso-profile> --region us-east-1 --output json
aws iam list-role-policies --role-name <your-sso-profile>-etl-stepfunctions-role --profile <your-sso-profile> --region us-east-1 --output json
aws iam get-role-policy --role-name <your-sso-profile>-etl-stepfunctions-role --policy-name <your-sso-profile>-etl-stepfunctions-policy --profile <your-sso-profile> --region us-east-1 --output json
aws iam list-attached-role-policies --role-name <your-sso-profile>-etl-stepfunctions-role --profile <your-sso-profile> --region us-east-1 --output json
aws iam get-role --role-name <your-sso-profile>-etl-eventbridge-role --profile <your-sso-profile> --region us-east-1 --output json
aws iam list-role-policies --role-name <your-sso-profile>-etl-eventbridge-role --profile <your-sso-profile> --region us-east-1 --output json
aws iam get-role-policy --role-name <your-sso-profile>-etl-eventbridge-role --policy-name <your-sso-profile>-etl-eventbridge-rolePolicy --profile <your-sso-profile> --region us-east-1 --output json
aws iam list-attached-role-policies --role-name <your-sso-profile>-etl-eventbridge-role --profile <your-sso-profile> --region us-east-1 --output json
aws ecr list-tags-for-resource --resource-arn arn:aws:ecr:us-east-1:<aws-account-id>:repository/<your-sso-profile>-etl --profile <your-sso-profile> --region us-east-1 --output json
aws sns list-tags-for-resource --resource-arn arn:aws:sns:us-east-1:<aws-account-id>:<your-sso-profile>-etl-alerts --profile <your-sso-profile> --region us-east-1 --output json
aws stepfunctions list-tags-for-resource --resource-arn arn:aws:states:us-east-1:<aws-account-id>:stateMachine:<your-sso-profile>-etl-pipeline --profile <your-sso-profile> --region us-east-1 --output json
aws events list-tags-for-resource --resource-arn arn:aws:events:us-east-1:<aws-account-id>:rule/<your-sso-profile>-etl-raw-created --profile <your-sso-profile> --region us-east-1 --output json
aws logs list-tags-for-resource --resource-arn arn:aws:logs:us-east-1:<aws-account-id>:log-group:/ecs/<your-sso-profile>-etl --profile <your-sso-profile> --region us-east-1 --output json
aws cloudwatch list-tags-for-resource --resource-arn arn:aws:cloudwatch:us-east-1:<aws-account-id>:alarm:<your-sso-profile>-etl-execution-failed --profile <your-sso-profile> --region us-east-1 --output json
```
