# Week 10 Terraform AWS EC2 Provisioning Evidence

Fill out every field below after running `terraform apply`, verifying the Nginx webpage at `website_url`, and running `terraform destroy`.

- **Student Name:** Kushal Timalsena
- **Student ID:** 7576188
- **AWS Region:** ap-southeast-2
- **Terraform Output `instance_id`:** i-04ea1d18c019438b8
- **Terraform Output `website_url`:** http://13.239.83.102
- **Cleanup Confirmed (`terraform destroy` Complete):** Yes (`Destroy complete! Resources: 2 destroyed.` — removed `i-04ea1d18c019438b8` and `sg-0b96eb2aa125d532c`)

## Reflection & Observations
1. **Summary of `terraform plan` & `terraform apply`:**
   - `terraform plan -var="aws_region=ap-southeast-2" -var="instance_type=t3.micro" -var="student_name=kushal"` planned **2 resources to add, 0 to change, 0 to destroy** (`aws_security_group.web_sg` and `aws_instance.web_server` using dynamically resolved Ubuntu 22.04 LTS AMI `ami-0b92d346932146955`).
   - `terraform apply` created `sg-0b96eb2aa125d532c` (5s) and `i-04ea1d18c019438b8` (15s) and output `instance_id = "i-04ea1d18c019438b8"`, `public_ip = "13.239.83.102"`, `website_url = "http://13.239.83.102"`.
   - `curl http://13.239.83.102` confirmed the live Nginx page displaying `"Provisioned Automatically with Terraform on AWS EC2!"`.
2. **Role of `terraform.tfstate` & Why It Must Never Be Committed:** `terraform.tfstate` maps HCL resource declarations to real AWS resource IDs, attributes, and metadata so Terraform can compute incremental diffs and cleanly destroy resources. It must never be committed to GitHub because it frequently contains sensitive attributes (passwords, tokens, private IPs, ARNs) in plaintext and causes state corruption/conflicts across machines; remote encrypted backends (such as S3 with locking) should be used for teams.
3. **Why `user_data.sh` Eliminated Manual SSH Setup:** EC2 `user_data` runs via `cloud-init` automatically on first boot as root, executing `apt-get update`, installing Nginx, writing `/var/www/html/index.html`, and enabling/starting `nginx` without needing SSH keys, manual logins, or interactive commands — making server bootstrapping fully repeatable.
4. **AWS Console Clicks (Week 2) vs. Terraform HCL (Week 10):** Console clicks are manual, slow, error-prone, and difficult to reproduce across environments or audit for drift. Terraform HCL declares infrastructure as version-controlled, lintable (`terraform fmt`), validatable (`terraform validate`), and peer-reviewable code that provisions identical infrastructure in seconds and guarantees complete teardown with one command.
5. **Cleanup Verification:** Ran `terraform destroy -auto-approve` which terminated `aws_instance.web_server` (`i-04ea1d18c019438b8`, 32s) and then deleted `aws_security_group.web_sg` (`sg-0b96eb2aa125d532c`, 2s) in dependency order (`Destroy complete! Resources: 2 destroyed.`), and removed local `.terraform/` and `terraform.tfstate*` files.
