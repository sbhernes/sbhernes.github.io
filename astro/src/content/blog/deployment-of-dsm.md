---
title: "Deploying VMware Data Services Manager with VCF Automation 9.1.1"
description: "A hands-on walkthrough of deploying DSM through VCF Automation, creating a provider organization and provisioning the first SQL Server database."
slug: "deployment-of-dsm"
publishedAt: 2026-12-01
draft: false
cover: "/assets/images/implementering_av_dsm_med_vcf_automation.png"
---

# Deploying Data Services Manager through VCF Automation

Most of my time with VMware Cloud Foundation has been spent on the infrastructure side. Data Services Manager (DSM) lets us offer databases as a service directly through VCF Automation.

This is my walkthrough of installing DSM in VCF Automation 9.1.1, configuring a dedicated provider organization, creating the relevant policies, and deploying the first SQL Server instance. I'm using the screenshots and notes from my own lab. The focus is on the VCF Automation workflow, not on networking troubleshooting.

## Before we start: DSM in the Software Depot

First, make sure the DSM software and appliance artifacts are available in your Software Depot. I used the VCF Download Tool to obtain the DSM appliance for my lab. If the depot does not have the required DSM components, sort that out before trying to install the service from Automation.

The rest of the guide assumes VCF Automation is working and that the region and Supervisor resources needed for DSM are already configured.

## 1. Install the DSM service from VCF Automation

From the VCF Automation Provider Management interface, open Service Management.

![VCF Automation provider navigation showing Service Management](/assets/images/dsm-deployment/dsm-p1-01.png)

In the VCF Services tab, find VMware Data Services Manager and click Install.

![Service Management with VMware Data Services Manager listed](/assets/images/dsm-deployment/dsm-p1-02.png)

After the service installation completes, open Actions → Edit. Installing the service isn't quite the end of the process: we still need to configure where DSM will run.

![DSM service card and Edit action](/assets/images/dsm-deployment/dsm-p2-01.png)

### Choose a deployment region

In the configuration wizard, select the region you want to use. I chose the region already configured for my lab.

![DSM region selection](/assets/images/dsm-deployment/dsm-p2-02.png)

### Configure the DSM service provider

Continue to Service Provider and select Configure.

![Service Provider step in the DSM wizard](/assets/images/dsm-deployment/dsm-p2-03.png)

The dialog contains the deployment-specific settings for the DSM service provider. Enter the values that apply to your environment, check the configuration, and finish the wizard.

![Configure Data Services Manager dialog](/assets/images/dsm-deployment/dsm-p2-04.png)

### Watch DSM deploy

VCF Automation now works through the DSM components. You can follow the status and component deployment from the service view.

![DSM deployment status](/assets/images/dsm-deployment/dsm-p3-01.png)

![VCF Service Components for DSM](/assets/images/dsm-deployment/dsm-p3-02.png)

Once the installation completes, return to Service Management and check that DSM is shown as healthy.

![Installed DSM service in Service Management](/assets/images/dsm-deployment/dsm-p3-03.png)

You can also find the DSM appliance in the Supervisor inventory or vCenter and check its assigned IP address.

![DSM appliance in vCenter inventory](/assets/images/dsm-deployment/dsm-p3-04.png)

## 2. Create a dedicated DSM provider organization

Next, I created a separate organization for the DSM provider. This keeps the provider setup distinct from ordinary workload organizations.

Go to Organizations → Create Organization and give it a recognizable name.

![Create organization: general details](/assets/images/dsm-deployment/org-p1-01.png)

Assign the appropriate region and proceed through the region settings.

![Create organization: region assignment](/assets/images/dsm-deployment/org-p1-02.png)

Configure the networking resources available to the organization and finish the wizard. Here I used the resources already prepared in my lab.

![Create organization: networking configuration](/assets/images/dsm-deployment/org-p1-03.png)

We now have the DSM service deployed and a dedicated DSM provider organization to use in the service configuration.

Return to the DSM service configuration. Under Advanced, choose the dedicated DSM provider organization created in the previous step. Make sure it is the intended provider organization before proceeding.

![DSM advanced settings for the provider organization](/assets/images/dsm-deployment/dsm-p4-03.png)

## 3. Configure DSM and create a Data Service Policy

Back in the provider interface, open Data Services Manager and select the region to configure. You should see the general DSM settings and deployment information.

![DSM provider configuration with region and deployments](/assets/images/dsm-deployment/dsm-p4-01.png)

Create a Data Service Policy for the database type you want to offer. The policy overview in my lab includes MySQL, PostgreSQL and SQL Server. For this walkthrough I'm starting with Microsoft SQL Server.

![DSM Data Service Policies](/assets/images/dsm-deployment/dsm-p4-02.png)

## 4. Configure the image registry

Before deploying SQL Server, check that DSM can access the required database images. Open the DSM appliance UI and navigate to Version & Upgrade → Image Registries.

![DSM appliance image registries](/assets/images/dsm-deployment/dsm-p4-04.png)

In my lab I added Microsoft's image registry for SQL Server. The screenshot shows an example of the registry settings. Use the endpoint and repository values appropriate for the images you need.

![Microsoft SQL Server image registry configuration](/assets/images/dsm-deployment/dsm-p5-01.png)

## 5. Select an Infrastructure Policy and namespace

The dedicated DSM provider organization has a default project. You can create more projects, namespaces, and VPCs later, but for this first deployment I kept things simple and used the default project.

In the target vCenter, select the vCenter object and navigate to Configure → DSM → Infrastructure Policies. Add the namespace that should be used for this deployment.

![vCenter DSM Infrastructure Policies](/assets/images/dsm-deployment/dsm-p5-02.png)

The Infrastructure Policy and namespace need to be in place before requesting the database instance.

## 6. Deploy the first SQL Server instance

Now for the fun part. Return to the VCF Automation provider interface, open Data Services Manager → SQL Servers, and create a new SQL Server instance.

![SQL Servers in VCF Automation](/assets/images/dsm-deployment/dsm-p5-03.png)

Start with the basic information: select the version and provide the required database settings and credentials.

![Create SQL Server: basic information](/assets/images/dsm-deployment/dsm-p5-04.png)

Continue through the Active Directory settings. Configure these for your environment as appropriate.

![Create SQL Server: Active Directory step](/assets/images/dsm-deployment/dsm-p5-05.png)

Review the remaining settings, including deployment topology, and submit the request.

![Create SQL Server: deployment topology](/assets/images/dsm-deployment/dsm-p5-06.png)

At this point my OneNote notes say the SQL Server instance is finished. I haven't included a completed-instance screenshot in the source material, so I'd like to add one here to show the resulting instance and its status.

<!-- TODO: Insert verified SQL Server instance screenshot, without passwords or secrets. -->

## 7. PostgreSQL: the next instance

The same DSM setup can also expose PostgreSQL through an appropriate Data Service Policy. My notes include the policy overview but do not yet show a PostgreSQL creation wizard or a finished PostgreSQL instance.

Rather than invent steps or screenshots I haven't captured, I'll complete this section with the actual PostgreSQL deployment from the lab.

<!-- TODO: Add PostgreSQL creation flow, selected policy, and final instance screenshot. -->

## Final thoughts

What I like about this approach is the split of responsibilities. The platform team prepares DSM, the provider organization, images and policies; then database instances can be provisioned through VCF Automation.

For this first round, I kept the setup straightforward: one DSM installation, one dedicated provider organization and the default project for SQL Server. Once that works, it's easier to extend it to more projects, policies and database services.

*This post is based on my own VCF Automation 9.1.1 lab. I'll update it with final instance screenshots and the PostgreSQL walkthrough.*