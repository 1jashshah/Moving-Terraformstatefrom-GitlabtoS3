**Step-by-Step Guide: Moving GitLab Managed Terraform State to AWS S3 Backend**
### **1.Identify Current State**
- In GitLab CI/CD, your pipeline is probably using:

variables: TF\_ADDRESS: "$CI\_API\_V4\_URL/projects/${CI\_PROJECT\_ID}/terraform/state/dev"

### **2. If you want you can Export the State File from GitLab**
If You need the **current state file** before switching.

- Option 1 (CLI):\
  ` `GitLab provides an API to download the state:

curl --header "PRIVATE-TOKEN: " 

"$CI\_API\_V4\_URL/projects//terraform/state/" 

--output terraform.tfstate
### **3. Configure New Backend (S3 + DynamoDB)**
In your Terraform code (backend.tf or inside terraform { backend "s3" { ... } }):

![](./images/image1.png)

terraform {

`  `backend "s3" {

`    `bucket         = "my-terraform-state-bucket"

`    `key            = "env/dev/terraform.tfstate"

`    `region         = "ap-south-1"

`    `dynamodb\_table = "terraform-locks"

`    `encrypt        = true

`  `}

}

- **Bucket**: your S3 bucket
- **key**: path for the state file
- **region**: your AWS region
- **Dynamodb\_table** (optional but recommended): for state locking

**4. Initialize and Migrate**

**Remove old configuration**\
`     `# -backend-config="address=$TF\_ADDRESS"\
`      `# -backend-config="lock\_address=$TF\_ADDRESS/lock"\
`      `# -backend-config="unlock\_address=$TF\_ADDRESS/lock"\
`      `# -backend-config="username=gitlab-ci-token"\
`      `# -backend-config="password=$CI\_JOB\_TOKEN"\
`      `# -backend-config="lock\_method=POST"\
`      `# -backend-config="unlock\_method=DELETE"**\
\


Make changes to .gitlab-ci.yml file

You can create an another stage name it migrate **or** you can make changes to init stage temporarily.

Terraform init –migrate terraform init -migrate-state

![](./images/image2.png)



![](./images/image3.png)
