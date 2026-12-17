# Harness DevSecOps Workshop with Spring Boot Sample App

Use the agenda below to jump directly to a lesson. Complete the [lab pre-read](#lab-pre-read) before starting the hands-on labs.

## Workshop Agenda

| Lesson | Session | Format | Objectives |
| :--- | :--- | :--- | :--- |
| [LES-0](#les-0) | Harness Fundamentals | Slide deck | Foundations for all objectives |
| [LES-1](#les-1) | Lab 1: Build | Standard lab | OBJ-1 |
| [LES-2](#les-2) | Lab 2: DevSecOps | Standard lab | OBJ-2 |
| [LES-3](#les-3) | Lab 3: Build the Spring Boot Sample Application from GitLab | Custom lab | OBJ-1 |
| [LES-4](#les-4) | Lab 4: Continuous Deploy - Frontend | Standard lab | OBJ-3 |
| [LES-5](#les-5) | Lab 5: Continuous Deploy - Backend | Standard lab | OBJ-4 |
| [LES-6](#les-6) | Lab 6: Validate Release | Standard lab | OBJ-4 |
| [LES-7](#les-7) | Lab 7: Governance / Policy as Code | Custom lab | Quality and compliance gates |
| [LES-8](#les-8) | Lab 8: SBOM Generation and Enforcement | Custom lab | OBJ-5, OBJ-6 |
| [LES-9](#les-9) | Lab 9: Analyze Development Metrics in Harness | Custom lab | Development metrics |
| [LES-10](#les-10) | Lab 10: Integrate the Vulnerability Remediation Agent into the SDLC | Custom lab | Vulnerability remediation |
| [LES-11](#les-11) | Lab 11: Integrate Code Reviews and Quality Gates into the SDLC | Custom lab | Code reviews and quality gates |

**Additional resources:** [Lab pre-read](#lab-pre-read) · [Optional advanced exercise: Block Critical CVEs](#optional-critical-cves)

---

<a id="les-0"></a>
## LES-0: Harness Fundamentals

**Format:** Instructor-led slide deck

This session introduces the Harness platform and the foundational concepts used throughout the workshop:

- Harness platform
- Harness Delegate
- Accounts, organizations, and projects
- Connectors
- Secrets

> **Slide deck placeholder:** Add the Harness Fundamentals slide deck or a link to the presentation.

[↑ Back to workshop agenda](#workshop-agenda)

---

<a id="lab-pre-read"></a>
## Lab Pre-read

Complete these checks before starting the hands-on labs.

### Change Projects

1. From the left-hand menu, click **Account**.
2. From the top navigation bar, select **Projects**.
3. Click the desired project. Everything will be scoped to that project.

<img width="410" height="275" alt="Selecting a project in Harness" src="https://github.com/user-attachments/assets/b4e736c3-8b7a-4043-89fa-3a690ff169ff" />

### Switch Harness Modules

You will switch between modules several times during the labs.

1. Click the **nine-dot** menu icon.
2. Select the module relevant to the step.
3. Begin the labs in **Unified View > Pipelines**.

<img width="362" height="193" alt="Switching Harness modules" src="https://github.com/user-attachments/assets/2d953dd9-b370-4308-9504-a9bf13f7fb9a" />

[↑ Back to workshop agenda](#workshop-agenda)

---

<a id="les-1"></a>
## LES-1 — Lab 1: Build

**Format:** Standard lab · **Objective:** OBJ-1

### Key Outcomes

- Configure a basic CI pipeline.
- Build and push artifacts to a remote repository.
- Run unit tests to verify build success.

### Overview

In this lab, you will set up a CI pipeline that runs source code tests, builds the executable, and pushes the artifact to a remote Docker repository. This establishes the foundation for a deployable artifact that can be promoted through environments.

### Walkthrough

#### Step 1: Create a Pipeline

1. In the Harness UI, navigate to **Projects** from the left-hand menu and select your assigned project.
2. Use the [Switch Harness Modules](#switch-harness-modules) pre-read instructions to enable the **Unified View**.

![Harness Unified View](https://lh7-us.googleusercontent.com/docsz/AD_4nXfhuMykMsIHl-7FjliWssHc0uwRpdLdrnq7GkGAI0g6UBZM69F1zpQ8ZA8N_vMqjpoGFYFR_weJk7OtOGGa2bksIaS6BlktwytmuJ1THM3e8O6tDT18HYWwFyGUye8ubsrHBChI8ORrCQ88JcKWpLjQ0DsXDS0NSZrkfZ4RUQ?key=cRG2cvp_PHVW0KG2Gq6Y_A)

3. From the left-hand menu, select **Pipelines**.
4. Click **+ Create a Pipeline**, enter the following values, then click **Start**.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | `workshop` | |
| How do you want to set up your pipeline? | Inline | Harness, rather than Git, will be the source of truth for the pipeline. |

#### Step 2: Add a Build Stage

1. From Pipeline Studio, click **Add Stage** and select **Build** as the stage type.
2. Enter the following values and click **Set Up Stage**.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Stage Name | `Build` | |
| Clone Codebase | Enabled | |
| Repository Name | `harness-devsecops` | |

#### Step 3: Configure Infrastructure

1. Navigate to the **Infrastructure** tab.
2. Configure the following value.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Infrastructure | Cloud | |

#### Step 4: Configure Execution Steps

Navigate to the **Execution** tab and add the following steps.

##### Test Intelligence

1. Click **Add Step**, then **Add Step** again.
2. Select **Test Intelligence** from the Step Library and configure the following values.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | `Run Tests With Intelligence` | |
| Command | `pip install pytest & cd ./python-tests` | The GitHub repository is a monorepo with applications and configuration in the same repository, so navigate to the application subfolder. |

3. Click **Apply Changes**.

##### Compile Application (Template)

1. Click **Add Step**, then **Use Template**.
2. Select the **Compile Application** template and configure the following value.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | `Compile` | |

3. Click **Apply Changes**.

##### Build and Push to Docker

1. Click **Add Step**, then **Add Step** again.
2. Select **Build and Push an image to Docker Registry** from the Step Library.
3. Click **Third Party Artifact Registry** and configure the following values.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | `Push to DockerHub` | |
| Docker Connector | dockerhub | Third Party Artifact Registry |
| Docker Repository | `nikpap/harness-workshop` | |
| Tags | `<+variable.username>-<+pipeline.sequenceId>` | Click the pin, select **Expression**, and paste the value. |
| **Optional Configuration** | | |
| Dockerfile | `/harness/frontend-app/harness-webapp/Dockerfile` | The location of the Dockerfile used to build the application. |
| Context | `/harness/frontend-app/harness-webapp` | The location from which to run the instructions in the Dockerfile. |

4. Click **Apply Changes**.

#### Step 5: Save and Test the Pipeline

1. Click **Save** to finalize the pipeline.
2. Click **Run** to execute it manually.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Branch Name | `main` | Prepopulated |

> [!WARNING]
> The policy engine rejects the pipeline execution. Continue to [LES-2 — Lab 2: DevSecOps](#les-2) to create a compliant pipeline.

[↑ Back to workshop agenda](#workshop-agenda)

---

<a id="les-2"></a>
## LES-2 — Lab 2: DevSecOps

**Format:** Standard lab · **Objective:** OBJ-2

### Key Outcomes

- Understand how governance plays a role in the path to production.
- Leverage reusable templates to standardize security scanning.
- Achieve DevSecOps practices with minimal developer friction.

### Overview

In this lab, the security team has implemented orchestration of **Fortify** and **OWASP** scans in reusable templates. Policies enforce the inclusion of these templates in all pipelines, ensuring security scans are always executed before deployment.

![Security scanning in the pipeline](https://lh7-us.googleusercontent.com/docsz/AD_4nXcLr5TGcKRWOjVgB_sCAHHEeLPyd6EBdnkt2-mq_imTkZbQMEwJD03Q1wZyhWqHxoCNIIYWJWlRbnZrvZn2pPYIwTzXlOGdhMDEgn-J2JnK7lVastmfpdwTqDHXjpP0DK3TgU1gM-Ec_0iZLicWV7KpgW2FdXUCcAtraDGaEz8hI3dpWGLXkg?key=cRG2cvp_PHVW0KG2Gq6Y_A)

### Walkthrough

#### Step 1: Add the Fortify Security Scan

1. In the existing pipeline, within the **Build** stage, **before** the **Push to DockerHub** step, click the **+** icon to add a new step.
2. Select **Use Template**.

![Adding a pipeline template](https://lh7-us.googleusercontent.com/docsz/AD_4nXeC5rTVxlk7DeZeU_cINwcKo6Nf2wVW9brQ9MiCEfppJwmU-uH3QcNZ53qTxhur57KeySksoDBg9EqjhgKOgAEDKon6iNz9cFxozBe9VZssV-t77VNo6t1zPUvm6e2NOZJDKncxd9c2GM4HE-h-L4cIOl4u6Uqx_azoKchMdg?key=cRG2cvp_PHVW0KG2Gq6Y_A)

3. Select **DevX Fortify Scan** and configure the following value.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | `Fortify` | |

4. Click **Apply Changes**.

#### Step 2: Add the OWASP Scan

1. In the existing pipeline, within the **Build** stage, **after** the **Push to DockerHub** step, click the **+** icon to add a new step.
2. Select **Use Template**.
3. Select **OWASP** and configure the following value.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | `OWASP` | |

4. Click **Apply Changes**.

#### Step 3: Run the Pipeline

1. Click **Save**, then **Run**, to execute the pipeline.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Branch Name | `main` | |

2. After the **Build and Push** stage is complete, navigate to the **Vulnerabilities** tab to see the deduplicated, normalized, and prioritized list of vulnerabilities discovered across your scanners.

### Value Callouts

| Aspect | Description |
| :--- | :--- |
| **Shift Left Security** | Security scans run during the build phase, catching vulnerabilities before deployment. |
| **Template Reusability** | Security steps are defined once and reused across all pipelines, ensuring consistency. |
| **Policy Enforcement** | Governance policies ensure security scans cannot be skipped. |
| **Unified View** | All vulnerabilities are deduplicated and prioritized in a single dashboard. |

[↑ Back to workshop agenda](#workshop-agenda)

---

<a id="les-3"></a>
## LES-3 — Lab 3: Build the Spring Boot Sample Application from GitLab

**Format:** Custom lab · **Objective:** OBJ-1

### Overview

In this lab, you will build the Spring Boot sample application from its GitLab source repository using a Harness CI pipeline.

### Walkthrough

#### Step 1: Build the Spring Boot Sample Application from GitLab

> **Placeholder:** Add the detailed steps for connecting to GitLab, configuring the Spring Boot build, running tests, and publishing the application artifact.

[↑ Back to workshop agenda](#workshop-agenda)

---

<a id="les-4"></a>
## LES-4 — Lab 4: Continuous Deploy - Frontend

**Format:** Standard lab · **Objective:** OBJ-3

### Key Outcomes

- Extend pipelines with deployment stages.
- Deploy Kubernetes services.
- Create custom Harness variables.

### Overview

In this lab, you will extend the existing pipeline to take the artifact built in the CI/Build stage and deploy it to a Kubernetes environment using a rolling deployment strategy.

### Walkthrough

#### Step 1: Add a Deployment Stage

1. In the existing pipeline, click **Add Stage** and select **Deploy** as the stage type.
2. Enter the following values and click **Set Up Stage**.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Stage Name | `frontend` | |
| Deployment Type | Kubernetes | |

#### Step 2: Configure the Service

1. Click **+ Add Service** and configure the following values.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | `frontend` | |
| Deployment Type | Kubernetes | |
| **Add Manifest** | | |
| Manifest Type | K8s Manifest | |
| K8s Manifest Store | Code | |
| Manifest Identifier | `templates` | |
| Repository | `harness-devsecops` | |
| Branch | `main` | |
| File/Folder Path | `harness-deploy/frontend/manifests` | |
| Values.yaml | `harness-deploy/frontend/values.yaml` | |
| **Add Artifact Source** | | |
| Artifact Repository Type | Docker Registry | |
| Docker Registry Connector | dockerhub | |
| Artifact Source Identifier | `frontend` | |
| Image Path | `nikpap/harness-workshop` | |
| Tag | `<+variable.username>-<+pipeline.sequenceId>` | Select the value, click the pin, select **Expression**, and paste the value. |

2. Click **Save** to close the service window, then click **Continue**.

#### Step 3: Configure the Environment

The target infrastructure has been pre-created. The application will be deployed to a Kubernetes cluster in the given namespace.

1. Click **- Select -** in the **Specify Environment** input box.
2. Select the **prod** environment and click **Apply Selected**.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | `prod` | Make sure to select the environment and infrastructure definition. |

3. Click **- Select -** in the **Specify Infrastructure** input box.
4. From the dropdown, select **k8s**.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | `k8s` | |

5. Click **Continue**.

#### Step 4: Configure the Execution Strategy

1. Select **Rolling** and click **Use Strategy**.

The frontend is a static application, so no canary deployment is needed.

#### Step 5: Save and Run

1. Click **Save** to finalize the deployment stage.
2. Click **Run** to execute the pipeline.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Branch Name | `main` | |

### Value Callouts

| Aspect | Description |
| :--- | :--- |
| **Unified Pipeline** | CI and CD are managed in a single pipeline, reducing handoffs. |
| **Kubernetes Native** | Harness provides native Kubernetes support with manifest management. |
| **Environment Reusability** | Environments and infrastructure can be reused across multiple services. |

[↑ Back to workshop agenda](#workshop-agenda)

---

<a id="les-5"></a>
## LES-5 — Lab 5: Continuous Deploy - Backend

**Format:** Standard lab · **Objective:** OBJ-4

### Key Outcomes

- Utilize complex deployment strategies to reduce blast radius.
- Implement approval gates for production deployments.

### Overview

In this lab, you will add a backend deployment stage using a canary deployment strategy with manual approval gates to minimize risk during production releases.

### Walkthrough

#### Step 1: Add the Backend Deployment Stage

1. In the existing pipeline, click **Add Stage** and select **Deploy** as the stage type.
2. Enter the following values and click **Set Up Stage**.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Stage Name | `backend` | |
| Deployment Type | Kubernetes | |

#### Step 2: Configure the Service

1. Click **- Select -** in the **Select Service** input box.
2. Select **backend**.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | `backend` | |

3. Click **Apply Selected**, then click **Continue**.

#### Step 3: Configure the Environment

The target infrastructure has been pre-created and was used in the previous stage. To reuse the same environment:

1. Click **- Propagate Environment From**.
2. Select **Stage [frontend]**.
3. Click **Continue**.

#### Step 4: Configure the Canary Deployment

1. Select **Canary** and click **Use Strategy**.
2. **After** the canary deployment and **before** the canary delete step, add a **Harness Approval** step with the following values.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | `Approval` | |
| User Groups | All Project Users | Select the project to see the **All Project Users** option. |

3. Click **Apply Changes**.

#### Step 5: Save and Run

1. Click **Save**, then click **Run**, to execute the pipeline.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Branch Name | `main` | |

2. While the canary deployment is waiting for approval, navigate to the web page and use the **Check Release** button to see if you can spot the canary.
3. From the left-hand menu, navigate to **Project Settings**.
4. Select **Project Variables**.
5. Find the application URL in the **`lab_endpoint`** variable.

<img width="1692" height="302" alt="The lab_endpoint project variable" src="https://github.com/user-attachments/assets/5a215845-eadc-479d-9c81-5185bf039243" />

![Canary release in the sample application](https://lh7-us.googleusercontent.com/docsz/AD_4nXfmb1N3lAe0EOnEun9neU9y3ilqy3HbxfnWfUMzF3FsykslwgQfU_W4pE0wlt5kYSp6_mTs7cVP0anhJ7uvtsytal2qX3ZEq3vvOT3DOBUzE9SZ3rpwkAHP6e_ExdRbo5VmN2kpxdFlp6u8iGaKwhW_uyAohEmJurkjmEB2Ww?key=cRG2cvp_PHVW0KG2Gq6Y_A)

#### Step 6: Replace Manual Approval with Continuous Verification

1. Edit the existing pipeline.
2. Select the **backend** stage and find the **Harness Approval** step between the Canary Deploy and Canary Destroy steps.
3. Delete the **Harness Approval** step.
4. **After** the canary deployment and **before** the canary delete step, add an **AI Verify** step with the following values.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | `Verify` | |
| Continuous Verification Type | Canary | |
| Duration | 15 min | |

5. Click **Save**, then click **Run**, to execute the pipeline.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Branch Name | `main` | |

### Value Callouts

| Aspect | Description |
| :--- | :--- |
| **Progressive Delivery** | Canary deployments reduce risk by gradually rolling out changes. |
| **Manual Gates** | Approval steps ensure human oversight for critical deployments. |
| **Environment Propagation** | Reusing environments across stages reduces configuration duplication. |

[↑ Back to workshop agenda](#workshop-agenda)

---

<a id="les-6"></a>
## LES-6 — Lab 6: Validate Release

**Format:** Standard lab · **Objective:** OBJ-4

### Key Outcomes

- Identify traffic differences between normal and canary instances.
- Automate release validation.

### Overview

In this lab, you will validate canary deployments by observing traffic distribution and monitoring application behavior during progressive rollouts.

### Walkthrough

#### Step 1: Observe Canary Traffic

1. While the canary deployment is ongoing, navigate to the web page.
2. From the left-hand menu, navigate to **Project Settings**.
3. Select **Project Variables**.
4. Find the application URL in the **`lab_endpoint`** variable.

<img width="1692" height="302" alt="The lab_endpoint project variable" src="https://github.com/user-attachments/assets/5a215845-eadc-479d-9c81-5185bf039243" />

5. Open the **Distribution Test** tab.
6. Click **Start** to run traffic generation.
7. Observe the traffic distribution between canary and stable instances.

#### Step 2: Validate Pipeline Execution

1. Return to the pipeline execution in Harness.
2. Validate the outcome of the verification step.
3. Observe how Harness automatically evaluates metrics during the canary phase.

![Pipeline verification results](https://lh7-us.googleusercontent.com/docsz/AD_4nXdbAmEJ5zQPsKlw_nEknWvYo97pm5eWCXr6vU8-GgIL0ulAOSH9N07PoEcVSknARVQo7Tgj1s31VHqR1I3hu2dMIO1rIX5HHcmTPXoQPoyo8CPv13OhnJN5WVcZqSwUXzdDHmm3PxUnhtpGVl0PAMJ_1wnuodvUbVPBOdnGKQ?key=cRG2cvp_PHVW0KG2Gq6Y_A)

![Canary verification metrics](https://lh7-us.googleusercontent.com/docsz/AD_4nXf-5oWX9OfvdmEb9MBm2_h2KKAa_QwmiJoM0fiKrTuxAr6GR4wxeulSlk48gyBK3dykrtIslDSkxpiGytrxH0JaxaQ4ZgTYxbmc8OenAH3nhGCvvOAxkWVjVBp1TRg_qQQi9z8OrNPK4udPtNL1LIyym6Ch5IMzrulFOcXhOQ?key=cRG2cvp_PHVW0KG2Gq6Y_A)

### Bonus Activities

- If verification fails, Harness defaults to manual intervention. Decide what happens next: rollback, ignore, or another action.
- Add a canary rollout from 10% to 50% traffic and observe how this impacts traffic distribution.

### Value Callouts

| Aspect | Description |
| :--- | :--- |
| **Automated Validation** | Harness validates deployments automatically, reducing manual testing. |
| **Traffic Shaping** | Canary deployments allow controlled traffic distribution for risk mitigation. |

[↑ Back to workshop agenda](#workshop-agenda)

---

<a id="les-7"></a>
## LES-7 — Lab 7: Governance / Policy as Code

**Format:** Custom lab

### Key Outcomes

- Implement quality and compliance gates in the pipeline.
- Create policies that evaluate when editing pipelines.
- Create policies that evaluate during pipeline execution.
- Test policy enforcement.

### Overview

In this lab, you will create and apply policies as code to enable governance and promote self-service. Quality and compliance gates ensure that production pipelines meet organizational requirements.

### Walkthrough

#### Step 1: Implement Quality and Compliance Gates

> **Placeholder:** Add the detailed steps for implementing and validating quality and compliance gates in the pipeline.

#### Step 2: Create a Policy to Require Approvals

##### Create the Policy

1. From the secondary menu, select **Project Settings**.
2. Under **Security & Governance**, select **Policies**.
3. Click **New Policy**.
4. Enter the following policy name.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Policy Name | `Production Approvals` | |

5. Click **Apply**.
6. From the suggested list, select **Pipeline - Approval** and click **Use This Sample**.
7. Click **Save**.

##### Create and Enable the Policy Set

1. Click **Policy Sets**.
2. Click **New Policy Set**.
3. Configure the following values.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Policy Set Name | `Production Policies` | |
| Entity Type | Pipeline | |
| Trigger Event | On Run | |
| Failure Strategy | Error & exit | |

4. Click **Continue**.
5. Click **+ Add Policy**.
6. Select **Production Approvals**.
7. Select **Error & Exit** for the failure strategy.
8. Click **Apply**.
9. Click **Finish**.
10. Toggle **Enabled** for the policy set.

#### Step 3: Test the Policy

1. Open your pipeline.
2. Try to run the pipeline and note the failure due to the lack of an approval stage.
3. Click **Save** and note the failure due to the lack of an approval stage.

#### Step 4: Add Approval Steps to Satisfy the Policy

##### Frontend Stage

1. Open the pipeline in edit mode and navigate to the **frontend** stage.
2. Before the rolling deployment step, add a **Harness Approval** step with the following values.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Step Name | `Approval` | |
| Type of Approval | Harness Approval | |
| User Groups | All Project Users | |

3. Click **Apply Changes**.

##### Backend Stage

1. Navigate to the **backend** stage.
2. Before the canary deployment block, add a **Harness Approval** step with the same configuration.
3. Click **Save** and note that the save succeeds without any policy failure.

### Value Callouts

| Aspect | Description |
| :--- | :--- |
| **Guardrails, Not Roadblocks** | Policies surface issues early without slowing down developers who follow best practices. |
| **Policy-as-Code** | Governance is defined in code and version-controlled—just like everything else. |
| **Scalable Compliance** | Teams can move fast while meeting security and audit requirements at scale. |

[↑ Back to workshop agenda](#workshop-agenda)

---

<a id="optional-critical-cves"></a>
## Optional Advanced Exercise: Block Critical CVEs

This exercise extends [LES-7 — Lab 7: Governance / Policy as Code](#les-7) with runtime enforcement based on vulnerability scan results.

### Key Outcomes

- Block critical CVEs from reaching production.
- Enforce security policies during runtime.

### Overview

In this exercise, you will create an advanced policy that blocks deployments when critical vulnerabilities are detected by security scanners such as OWASP.

### Walkthrough

#### Step 1: Create a Policy to Block Critical CVEs

1. From the secondary menu, select **Project Settings**.
2. Select **Policies**.
3. Click the **Policies** tab.
4. Click **+ New Policy** and configure the following value.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | `Runtime OWASP CVEs` | |

5. Click **Apply**.
6. Set the REGO policy to the following and click **Save**.

```opa
package pipeline_environment
deny[sprintf("Node OSS Can't contain any critical vulnerability '%d'", [input.NODE_OSS_CRITICAL_COUNT])] {
   input.NODE_OSS_CRITICAL_COUNT != 0
}
```

#### Step 2: Create a Policy Set

1. Select the **Policy Sets** tab.
2. Click **+ New Policy Set** and configure the following values.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | `Criticals Not Allowed` | |
| Entity Type | Custom | |
| Event Evaluation | On Step | |
| Policy to Evaluate | Runtime OWASP CVEs | |

3. Click **Apply**.
4. Click **Finish**.
5. Toggle **Enforced**.

#### Step 3: Add the Policy to the Pipeline

1. Open your pipeline.
2. Go to a previous execution and copy the **CRITICAL** output variable from the OWASP step.

![Copying the CRITICAL output variable](https://lh7-us.googleusercontent.com/docsz/AD_4nXfYQ7ba5Q_cQ9xy2AFVZ5Mt0iZPYbyQDmBonp0pBQA13Z_IUeYdK8gRSbddtf_V3bSRfbhKWDbRSUVJTx3BTCc_VmwLIWyWLkdh89nLh0sEBA6fqQxTy0NADZ0YPZwCirNycRVGUQACdItaBotovPs5Hg6CmRpQHk5ysgV6RUlhSbIbkNxmHAo?key=cRG2cvp_PHVW0KG2Gq6Y_A)

3. Select the **frontend** stage.
4. Before the **Rollout Deployment** Step Group, add a **Policy** step with the following values.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | `Policy - No Critical CVEs` | |
| Entity Type | Custom | |
| Policy Set | Criticals Not Allowed | Make sure to select the **Project** tab. |
| Payload | `{"NODE_OSS_CRITICAL_COUNT": <variable>}` | Set the field type to **Expression**, then replace `<variable>` with the OWASP output variable CRITICAL path. |

5. Click **Apply Changes**.

#### Step 4: Test the Policy

1. Save and execute the pipeline.
2. Note that the pipeline fails at the policy evaluation step due to critical vulnerabilities found by OWASP.

### Value Callouts

| Aspect | Description |
| :--- | :--- |
| **Security by Default** | Critical vulnerabilities are automatically blocked from production. |
| **Runtime Enforcement** | Policies evaluate real scan results, not just configuration. |
| **Risk Mitigation** | High-severity issues are caught before deployment, reducing attack surface. |
| **Compliance Automation** | Security policies are enforced consistently across all pipelines without manual oversight. |

[↑ Back to workshop agenda](#workshop-agenda)

---

<a id="les-8"></a>
## LES-8 — Lab 8: SBOM Generation and Enforcement

**Format:** Custom lab · **Objectives:** OBJ-5, OBJ-6

### Overview

In this lab, you will generate a Software Bill of Materials (SBOM) for application artifacts and enforce SBOM requirements in the pipeline.

### Walkthrough

#### Step 1: Generate and Enforce an SBOM

> **Placeholder:** Add the detailed steps for configuring SBOM generation, defining enforcement requirements, and verifying the pipeline behavior.

[↑ Back to workshop agenda](#workshop-agenda)

---

<a id="les-9"></a>
## LES-9 — Lab 9: Analyze Development Metrics in Harness

**Format:** Custom lab

### Overview

In this lab, you will analyze development metrics from Harness to understand delivery performance and identify opportunities for improvement.

### Walkthrough

#### Step 1: Analyze Development Metrics

> **Placeholder:** Add the detailed steps for accessing development metrics, interpreting the results, and identifying improvement opportunities.

[↑ Back to workshop agenda](#workshop-agenda)

---

<a id="les-10"></a>
## LES-10 — Lab 10: Integrate the Vulnerability Remediation Agent into the SDLC

**Format:** Custom lab

### Overview

In this lab, you will integrate the Vulnerability Remediation Agent into the software development lifecycle to support vulnerability remediation workflows.

### Walkthrough

#### Step 1: Integrate the Vulnerability Remediation Agent

> **Placeholder:** Add the detailed steps for configuring the Vulnerability Remediation Agent, integrating it into the SDLC, and validating the remediation workflow.

[↑ Back to workshop agenda](#workshop-agenda)

---

<a id="les-11"></a>
## LES-11 — Lab 11: Integrate Code Reviews and Quality Gates into the SDLC

**Format:** Custom lab

### Overview

In this lab, you will integrate code reviews and quality gates into the software development lifecycle to enforce code quality requirements.

### Walkthrough

#### Step 1: Integrate Code Reviews and Quality Gates

> **Placeholder:** Add the detailed steps for configuring code reviews, adding quality gates to the SDLC, and validating their enforcement.

[↑ Back to workshop agenda](#workshop-agenda)
