Role            |	    Who Uses It	      |What They Can Do
NetworkAdmin    |Infrastructure team	  |Full VPC, subnets, security groups, Flow Logs
Developer       |	App developers	      |EC2, Lambda, S3, RDS — no IAM changes
DBAdmin	        |Database team	        |RDS, DynamoDB, Secrets Manager
SecurityAuditor	|Security/compliance	  |CloudTrail, IAM (read-only), VPC Flow Logs
ReadOnly	      |Stakeholders         	|View everything, change nothing
