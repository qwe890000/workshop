---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---
{{% notice warning %}}
⚠️ **Note:** The information below is for reference purposes only. Please **do not copy verbatim** for your report, including this warning.
{{% /notice %}}

<div style="font-size: 1.125rem; line-height: 1.8; color: #2c3e50;">

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">Provision Oracle Database@AWS Resources Using Terraform</h2>

<p style="margin-bottom: 1rem;">Automating the deployment of Oracle Database@AWS resources helps balance performance, scalability, and infrastructure consistency. With Oracle Database@AWS (ODB@AWS), Oracle brings the Exadata platform directly into AWS data centers, allowing enterprises to use high-performance Oracle Database while taking advantage of the broader AWS service ecosystem.</p>

<p style="margin-bottom: 1rem;">Deploying a complete Oracle Database@AWS environment still requires multiple configuration steps: setting up ODB Network, deploying Exadata Infrastructure, creating VM Cluster, and connecting with Amazon VPC. Doing this entirely through the AWS Console can be complex, time-consuming, and error-prone as environments grow.</p>

<p style="margin-bottom: 1.5rem;">In this blog, we will explore how to use Terraform to automate the entire Oracle Database@AWS deployment process. Through Infrastructure as Code (IaC), organizations can standardize infrastructure, reduce configuration errors, and deploy Oracle systems on AWS quickly and consistently.</p>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">Architecture Guidance</h2>

<p style="margin-bottom: 1rem;">Oracle Database@AWS is designed to combine the performance of Oracle Exadata with the scalability and flexibility of AWS. Instead of operating Oracle Database on separate infrastructure, enterprises can deploy it directly on AWS infrastructure while keeping the Exadata optimizations.</p>

<p style="margin-bottom: 1rem;">In this model, Terraform acts as the coordinator for the entire resource creation process. Infrastructure components are defined using HashiCorp Configuration Language (HCL), and Terraform automatically deploys resources in the correct dependency order.</p>

<p style="margin-bottom: 1rem;">The solution includes four main components:</p>

<ul style="list-style-type: none; padding-left: 0; margin-bottom: 1.5rem;">
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    <strong>ODB Network:</strong> Dedicated network connecting AWS and Oracle Cloud Infrastructure (OCI) with low-latency connectivity.
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    <strong>Oracle Exadata Infrastructure:</strong> Exadata hardware deployed directly inside an AWS Availability Zone for high-performance data processing.
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    <strong>Exadata VM Cluster:</strong> Virtual machine cluster running Oracle Grid Infrastructure and Oracle Database.
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    <strong>ODB Peering Connection:</strong> Private network connection between Amazon VPC and ODB Network so applications on AWS can access Oracle Database securely.
  </li>
</ul>

<p style="margin-bottom: 1.5rem;">Once these components are created successfully, the enterprise can deploy Oracle Database with full scalability, high availability, and integration with other AWS services.</p>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">Why Use Terraform?</h2>

<p style="margin-bottom: 1rem;">Terraform is one of the most popular Infrastructure as Code tools today. Instead of manually operating the AWS Management Console, the entire infrastructure is described as HCL source code. Terraform reads these configuration files and automatically creates resources in the correct dependency order.</p>

<p style="margin-bottom: 1rem;">Applying Terraform provides multiple benefits:</p>

<ul style="list-style-type: none; padding-left: 0; margin-bottom: 1.5rem;">
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #27ae60; font-weight: bold;">✓</span>
    Fully automate infrastructure deployment.
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #27ae60; font-weight: bold;">✓</span>
    Eliminate manual configuration steps in the AWS Console.
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #27ae60; font-weight: bold;">✓</span>
    Ensure consistent configuration across Development, Testing, and Production.
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #27ae60; font-weight: bold;">✓</span>
    Easily manage changes through Git.
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #27ae60; font-weight: bold;">✓</span>
    Reuse configurations across multiple projects.
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #27ae60; font-weight: bold;">✓</span>
    Extend or update infrastructure without disrupting existing resources.
  </li>
</ul>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">Prerequisites</h2>

<p style="margin-bottom: 1rem;">Before running Terraform, make sure the following preparations are complete:</p>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">1. Register Oracle Database@AWS</h3>

<p style="margin-bottom: 1.5rem;">The enterprise needs to register the Oracle Database@AWS service through AWS Marketplace and complete the Oracle onboarding process.</p>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">2. Link Accounts</h3>

<p style="margin-bottom: 1.5rem;">The AWS account must be linked with the Oracle Cloud Infrastructure (OCI) tenancy so Terraform can manage resources on both platforms.</p>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">3. Configure Terraform Providers</h3>

<p style="margin-bottom: 1rem;">Terraform needs both providers configured:</p>

<ul style="list-style-type: none; padding-left: 0; margin-bottom: 1.5rem;">
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    AWS Provider
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    OCI Provider
  </li>
</ul>

<p style="margin-bottom: 1.5rem;">These providers allow Terraform to interact with the APIs of both AWS and Oracle Cloud.</p>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">4. Set Up IAM Permissions</h3>

<p style="margin-bottom: 1.5rem;">The account used for Terraform needs full permissions to create, update, and delete resources on both AWS and Oracle Cloud.</p>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">Deployment Steps</h2>

<p style="margin-bottom: 1rem;">Terraform creates Oracle Database@AWS components in the correct dependency order. Each component is defined as a Terraform resource.</p>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">Step 1. Initialize ODB Network</h3>

<p style="margin-bottom: 1rem;">The first step is to create an Oracle Database Network, which establishes a private connection between AWS and Oracle Cloud Infrastructure.</p>

<p style="margin-bottom: 0.5rem;"><strong>Example Terraform configuration:</strong></p>

```hcl
resource "aws_odb_network" "example" {
  display_name         = "odb-my-net"
  availability_zone_id = "use1-az6"
  client_subnet_cidr   = "10.2.0.0/24"
  backup_subnet_cidr   = "10.2.1.0/24"
  s3_access            = "DISABLED"
  zero_etl_access      = "DISABLED"
  tags = {
    "env" = "dev"
  }
}
```

<p style="margin-bottom: 1rem;">This configuration defines the ODB Network name, Availability Zone, client and backup subnets, S3 access, and Zero-ETL access. After this step, all Oracle Database resources will be deployed on the newly created ODB Network.</p>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">Step 2. Deploy Oracle Exadata Infrastructure</h3>

<p style="margin-bottom: 1rem;">Next, Terraform initializes the Exadata hardware infrastructure.</p>

<p style="margin-bottom: 0.5rem;"><strong>Example Terraform configuration:</strong></p>

```hcl
resource "aws_odb_cloud_exadata_infrastructure" "example" {
  display_name         = "my-exa-infra"
  availability_zone    = "use1-az6"
  shape                = "exadata.oci.x11m"
  database_server_type = "X11M"
  storage_server_type  = "X11M-HC"
  maintenance_window {
    custom_action_timeout_in_mins = 16
    days_of_week = [{ name = "MONDAY" }, { name = "TUESDAY" }]
    hours_of_day = [11, 16]
    is_custom_action_timeout_enabled = true
    lead_time_in_weeks = 3
    months = [{ name = "FEBRUARY" }, { name = "MAY" }, { name = "AUGUST" }, { name = "NOVEMBER" }]
    patching_mode = "ROLLING"
    preference = "CUSTOM_PREFERENCE"
    weeks_of_month = [2, 4]
  }
  tags = {
    "env" = "dev"
  }
}
```

<p style="margin-bottom: 1.5rem;">Oracle Exadata Infrastructure provides dedicated hardware optimized for Oracle Database workloads. At this step, the administrator can choose configurations such as compute node, storage server, storage capacity, and Availability Zone. Terraform automatically links the Exadata Infrastructure with the ODB Network created in the previous step.</p>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">Step 3. Initialize Exadata VM Cluster</h3>

<p style="margin-bottom: 1rem;">After the Exadata Infrastructure is ready, Terraform continues by deploying the VM Cluster.</p>

<p style="margin-bottom: 0.5rem;"><strong>Example Terraform configuration:</strong></p>

```hcl
resource "aws_odb_cloud_vm_cluster" "example" {
  display_name                    = "my-vm-cluster"
  cloud_exadata_infrastructure_id = "<exadata-infra-id>"
  odb_network_id                  = "<odb-network-id>"
  cpu_core_count                  = 6
  gi_version                      = "23.0.0.0"
  hostname_prefix                 = "apollo12"
  ssh_public_keys                 = ["your-ssh-public-key"]
  license_model                   = "LICENSE_INCLUDED"
  data_storage_size_in_tbs        = 20.0
  db_servers                      = ["db-server-1", "db-server-2"]
  db_node_storage_size_in_gbs     = 120.0
  memory_size_in_gbs              = 60
  tags = {
    "env" = "dev"
  }
}
```

<p style="margin-bottom: 1rem;">The VM Cluster is the direct runtime environment for Oracle Database. Here, administrators can configure CPU cores, memory, Oracle Grid Infrastructure, Oracle Home, and the Oracle Database version. With Terraform, all these parameters are stored as source code, making it easy to extend or reuse across different environments.</p>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">Step 4. Set Up ODB Peering Connection</h3>

<p style="margin-bottom: 1rem;">After the Oracle Database Infrastructure is created, the final step is to establish a private network connection between Amazon VPC and the ODB Network.</p>

<p style="margin-bottom: 0.5rem;"><strong>Example Terraform configuration:</strong></p>

```hcl
resource "aws_odb_network_peering_connection" "example" {
  display_name   = "example-peering"
  odb_network_id = "<odb-network-id>"
  peer_network_id = "<vpc-id>"
  tags = {
    "env" = "dev"
  }
}
```

<p style="margin-bottom: 1.5rem;">The Peering Connection allows applications running on Amazon EC2, Amazon ECS, or Amazon EKS to access Oracle Database through a private network connection, reducing latency and increasing security. After Terraform completes this step, the entire Oracle Database@AWS infrastructure is ready for database deployment and integration.</p>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">Post-Deployment Architecture</h2>

<p style="margin-bottom: 1rem;">After Terraform finishes provisioning, the entire Oracle Database@AWS infrastructure is created in the correct dependency order. Terraform automatically manages relationships between resources, so administrators do not need to perform manual actions in the AWS Console.</p>

<p style="margin-bottom: 1rem;">The post-deployment architecture includes the following components:</p>

<table style="width: 100%; border-collapse: collapse; margin-bottom: 1.5rem; box-shadow: 0 2px 8px rgba(0,0,0,0.1);">
  <thead style="background-color: #3498db; color: white;">
    <tr>
      <th style="padding: 0.875rem; text-align: left; font-weight: 600;">Component</th>
      <th style="padding: 0.875rem; text-align: left; font-weight: 600;">Role</th>
    </tr>
  </thead>
  <tbody style="background-color: #f8f9fa;">
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>ODB Network</strong></td>
      <td style="padding: 0.875rem;">Private network connecting AWS and Oracle Cloud Infrastructure (OCI).</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6; background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>Oracle Exadata Infrastructure</strong></td>
      <td style="padding: 0.875rem;">Exadata hardware infrastructure for Oracle Database workloads.</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>Oracle Exadata VM Cluster</strong></td>
      <td style="padding: 0.875rem;">Environment running Oracle Grid Infrastructure and Oracle Database.</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6; background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>ODB Peering Connection</strong></td>
      <td style="padding: 0.875rem;">Connection between Amazon VPC and ODB Network for application access.</td>
    </tr>
    <tr style="border-bottom: 1px solid #dee2e6;">
      <td style="padding: 0.875rem;"><strong>AWS Provider</strong></td>
      <td style="padding: 0.875rem;">Manages and deploys AWS resources.</td>
    </tr>
    <tr style="background-color: #ffffff;">
      <td style="padding: 0.875rem;"><strong>OCI Provider</strong></td>
      <td style="padding: 0.875rem;">Manages Oracle Cloud Infrastructure resources.</td>
    </tr>
  </tbody>
</table>

<p style="margin-bottom: 1.5rem;">All resources are managed in <strong>Terraform State</strong>, making it easy to track infrastructure status and make future updates or extensions.</p>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">Deployment Steps with Terraform</h2>

<p style="margin-bottom: 1rem;">AWS provides a sample GitHub project to help users quickly deploy Oracle Database@AWS using Terraform.</p>

<p style="margin-bottom: 0.5rem;"><strong>First, clone the source code:</strong></p>

```bash
git clone https://github.com/aws-samples/sample-odb-launch-using-terraform.git
cd sample-odb-launch-using-terraform
```

<p style="margin-bottom: 0.5rem; margin-top: 1rem;"><strong>Initialize Terraform:</strong></p>

```bash
terraform init
```

<p style="margin-bottom: 1rem;">This command downloads the required providers, including the AWS Provider and OCI Provider.</p>

<p style="margin-bottom: 0.5rem;"><strong>Next, review the deployment plan:</strong></p>

```bash
terraform plan
```

<p style="margin-bottom: 1rem;">Terraform analyzes the source code and displays the list of resources that will be created, updated, or deleted.</p>

<p style="margin-bottom: 0.5rem;"><strong>If all configurations are correct, deploy:</strong></p>

```bash
terraform apply
```

<p style="margin-bottom: 1rem;">Terraform will sequentially:</p>

<ol style="margin-bottom: 1.5rem; padding-left: 1.5rem;">
  <li style="margin-bottom: 0.5rem;">Create ODB Network.</li>
  <li style="margin-bottom: 0.5rem;">Initialize Oracle Exadata Infrastructure.</li>
  <li style="margin-bottom: 0.5rem;">Create Oracle Exadata VM Cluster.</li>
  <li style="margin-bottom: 0.5rem;">Set up ODB Peering Connection.</li>
  <li style="margin-bottom: 0.5rem;">Update Terraform State.</li>
</ol>

<p style="margin-bottom: 1.5rem;">After completion, the Oracle Database@AWS environment is ready for database deployment and application connectivity.</p>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">Best Practices</h2>

<p style="margin-bottom: 1rem;">For Oracle Database systems in enterprise environments, AWS recommends the following practices:</p>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">1. Always run <code>terraform plan</code> before <code>terraform apply</code></h3>

<p style="margin-bottom: 1.5rem;">Reviewing the deployment plan helps detect unwanted changes early before affecting Production.</p>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">2. Manage Terraform State Remotely</h3>

<p style="margin-bottom: 1rem;">Avoid storing the <code>terraform.tfstate</code> file locally. Instead, use:</p>

<ul style="list-style-type: none; padding-left: 0; margin-bottom: 1.5rem;">
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Amazon S3 to store the state file.
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Amazon DynamoDB to lock the state.
  </li>
</ul>

<p style="margin-bottom: 1.5rem;">This allows multiple team members to work concurrently without conflicts.</p>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">3. Manage Source Code with Git</h3>

<p style="margin-bottom: 1rem;">Store all Terraform code on GitHub or GitLab to:</p>

<ul style="list-style-type: none; padding-left: 0; margin-bottom: 1.5rem;">
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Track change history.
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Perform code reviews.
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Restore configurations when needed.
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Integrate CI/CD pipelines.
  </li>
</ul>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">4. Separate Environments</h3>

<p style="margin-bottom: 1rem;">Use variables or Terraform Workspaces to separate environments:</p>

<ul style="list-style-type: none; padding-left: 0; margin-bottom: 1.5rem;">
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Development
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Testing
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Staging
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    Production
  </li>
</ul>

<p style="margin-bottom: 1.5rem;">This reduces cross-environment impact and simplifies deployment.</p>

<h3 style="font-size: 1.35rem; font-weight: 600; margin-top: 1.75rem; margin-bottom: 0.875rem; color: #34495e;">5. Avoid Manual AWS Console Changes</h3>

<p style="margin-bottom: 1.5rem;">After applying Infrastructure as Code, make all changes through Terraform rather than editing resources directly in the AWS Console. This avoids <strong>Configuration Drift</strong> and keeps actual infrastructure aligned with source code.</p>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">Target Audience</h2>

<p style="margin-bottom: 1rem;">The Oracle Database@AWS + Terraform solution is suitable for multiple technical groups:</p>

<ul style="list-style-type: none; padding-left: 0; margin-bottom: 1.5rem;">
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    <strong>Database Administrators (DBA):</strong> Automate Oracle Database provisioning and administration.
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    <strong>Cloud Engineers:</strong> Standardize Oracle infrastructure on AWS using IaC.
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    <strong>DevOps Engineers:</strong> Integrate database deployment into CI/CD pipelines.
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    <strong>Enterprise Architects:</strong> Design scalable, maintainable Oracle Database infrastructure.
  </li>
  <li style="margin-bottom: 0.75rem; padding-left: 1.5rem; position: relative;">
    <span style="position: absolute; left: 0; color: #3498db; font-weight: bold;">▸</span>
    <strong>Enterprise Organizations:</strong> Migrating Oracle Database from on-premises to AWS while preserving Exadata-level performance.
  </li>
</ul>

---

<h2 style="font-size: 1.75rem; font-weight: 700; margin-top: 2.5rem; margin-bottom: 1.25rem; color: #2c3e50; border-bottom: 2px solid #3498db; padding-bottom: 0.5rem;">Conclusion</h2>

<p style="margin-bottom: 1rem;">Oracle Database@AWS provides a new approach for running Oracle Database on AWS by combining Exadata performance with the AWS service ecosystem. However, it also involves configuring many infrastructure components and requires consistency during deployment.</p>

<p style="margin-bottom: 1rem;">Terraform solves this challenge through <strong>Infrastructure as Code</strong>, allowing the entire infrastructure to be defined as source code rather than manual console operations. With automation, version control, and reusable configurations, Terraform shortens deployment time, reduces configuration risk, and improves long-term operational efficiency.</p>

<p style="margin-bottom: 1.5rem;">For organizations building or modernizing Oracle Database infrastructure on AWS, combining Oracle Database@AWS with Terraform is a practical solution for standardizing deployment, increasing scalability, and simplifying long-term administration.</p>

<p style="margin-bottom: 0;"><strong>Source:</strong> AWS Database Blog - Provision Oracle Database@AWS resources using Terraform.</p>

</div>
