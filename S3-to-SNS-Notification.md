# Configuration from the AWS Console
1. Create a new SNS topic
2. Edit the topic policy to
```
{
  "Version": "2008-10-17",
  "Id": "__default_policy_ID",
  "Statement": [
    {
      "Sid": "__default_statement_ID",
      "Effect": "Allow",
      "Principal": {
        "AWS": "*"
      },
      "Action": [
        "SNS:GetTopicAttributes",
        "SNS:SetTopicAttributes",
        "SNS:AddPermission",
        "SNS:RemovePermission",
        "SNS:DeleteTopic",
        "SNS:Subscribe",
        "SNS:ListSubscriptionsByTopic",
        "SNS:Publish",
        "SNS:Receive"
      ],
      "Resource": "arn:aws:sns:xxxxx:xxxxx:<topic-name>",
      "Condition": {
        "ArnLike": {
          "AWS:SourceArn": "arn:aws:s3:*:*:<bucket-name>"
        }
      }
    }
  ]
}
```

3. Go to your bucket in S3, open Properties
4. Click on the `Events` under `Advanced Settings` and `Add notification`
5. Select S3 event, set your prefix, and select your SNS topic
