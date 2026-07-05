### installation on dev side

1. __install aws cli on your device__
2. __login to aws cli with your aws credentials__
3. __install helm__ 
   Helm document [installation](https://helm.sh/docs/intro/install/).
4. __install s3 plugin on the Helm__
```bash 
helm plugin install https://github.com/hypnoglow/helm-s3.git
```  
5. __login Helm to access the registry repo through aws cli__ 
```bash
aws ecr get-login-password \
    --region eu-west-2 | helm registry login \
    --username AWS \
    --password-stdin <YOUR AWS ACCOUNT ID>.dkr.ecr.eu-west-2.amazonaws.com
```

6. __init the remote repository__ 
```bash 
helm s3 init s3://helm-charts/charts/
```  
7. __pull helm chart repository__ 
```bash 
git clone https://git-codecommit.eu-west-1.amazonaws.com/v1/repos/helm-chart
``` 
8. __change directory path__ 
```bash 
cd helm-chart/charts
``` 
### making a package
```bash
helm package nodejs-api
```

### push a package to the s3 repository
```bash
helm s3 push ./nodejs-api-v1.tgz <RepoName>
```

### updating and fetching last changes 
```bash
helm repo update
```

### packages list 
```bash
helm search repo
```


### Eks & Helm chart [Guid](https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/deploy-kubernetes-resources-and-packages-using-amazon-eks-and-a-helm-chart-repository-in-amazon-s3.html)


### push to gitlab registry
```bash
curl --fail-with-body --request POST --user <username>:<token> --form "chart=@nextJs-1.1.0.tgz" "https://gitlab.com/api/v4/projects/68874077/packages/helm/api/codeer/charts"

```

### git repo URL
```bash 

https://gitlab.com/api/v4/projects/68874077/packages/helm/codeer
```