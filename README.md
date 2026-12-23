### Usage

#### Please paste below code

```
module "ecs-cluster" {
  source            = "farrukh90/ecs-cluster/aws"
  name              = "cluster_name"
  containerInsights = "enabled"
}
```

#### Please run the following commands 
```
terraform init 
terraform apply -auto-approve
```
