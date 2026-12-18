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

> **Screenshot placeholder:** Harness Unified View with **Pipelines** selected.

3. From the left-hand menu, select **Pipelines**.
4. Click **+ Create a Pipeline**, enter the following values, then click **Start**.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | <pre>`workshop`</pre> | |
| How do you want to set up your pipeline? | Inline | Harness, rather than Git, will be the source of truth for the pipeline. |

#### Step 2: Add a Build Stage

1. From Pipeline Studio, click **Add Stage** and select **Build** as the stage type.
2. Enter the following values and click **Set Up Stage**.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Stage Name | <pre>`Build`</pre> | |
| Clone Codebase | Enabled | |
| Repository Name | <pre>`harness-devsecops`</pre> | |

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
| Name | <pre>`Run Tests With Intelligence`</pre> | |
| Command | <pre>`pip install pytest & cd ./python-tests`</pre> | The GitHub repository is a monorepo with applications and configuration in the same repository, so navigate to the application subfolder. |

3. Click **Apply Changes**.

##### Compile Application (Template)

1. Click **Add Step**, then **Use Template**.
2. Select the **Compile Application** template and configure the following value.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | <pre>`Compile`</pre> | |

3. Click **Apply Changes**.

##### Build and Push to Docker

1. Click **Add Step**, then **Add Step** again.
2. Select **Build and Push an image to Docker Registry** from the Step Library.
3. Click **Third Party Artifact Registry** and configure the following values.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | <pre>`Push to DockerHub`</pre> | |
| Docker Connector | dockerhub | Third Party Artifact Registry |
| Docker Repository | <pre>`nikpap/harness-workshop`</pre> | |
| Tags | <pre>`<+variable.username>-<+pipeline.sequenceId>`</pre> | Click the pin, select **Expression**, and paste the value. |
| **Optional Configuration** | | |
| Dockerfile | <pre>`/harness/frontend-app/harness-webapp/Dockerfile`</pre> | The location of the Dockerfile used to build the application. |
| Context | <pre>`/harness/frontend-app/harness-webapp`</pre> | The location from which to run the instructions in the Dockerfile. |

4. Click **Apply Changes**.

#### Step 5: Save and Test the Pipeline

1. Click **Save** to finalize the pipeline.
2. Click **Run** to execute it manually.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Branch Name | <pre>`main`</pre> | Prepopulated |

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

![](images/DevSecOpsPipeline.png)

### Walkthrough

#### Step 1: Add the Fortify Security Scan

1. In the existing pipeline, within the **Build** stage, **before** the **Push to DockerHub** step, click the **+** icon to add a new step.
2. Select **Use Template**.  
  
![](images/AddFortifyScan.png)

3. Select **DevX Fortify Scan** and configure the following value.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | <pre>`Fortify`</pre> | |

4. Click **Apply Changes**.

#### Step 2: Add the OWASP Scan

1. In the existing pipeline, within the **Build** stage, **after** the **Push to DockerHub** step, click the **+** icon to add a new step.
2. Select **Use Template**.
3. Select **OWASP** and configure the following value.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | <pre>`OWASP`</pre> | |

4. Click **Apply Changes**.

#### Step 3: Run the Pipeline

1. Click **Save**, then **Run**, to execute the pipeline.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Branch Name | <pre>`main`</pre> | |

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

#### Step 1: Create GitLab Connector

In this step, you create a custom GitLab connector to link Harness with a self-hosted or cloud-hosted GitLab instance.

- Open the Project Settings (⚙ Icon) and select **Connectors**
- Press **+ New Collector**
- Select **GitLab**
- Name the GitLab Connector <pre>`GitLab Demo Repo`</pre>
- Select **Repository** and keep Connection Type on **HTTP**
- Use the following Url as **GitLab Repository URL** <pre>`https://gitlab.com/oo.lab/workshop-8bb90885`</pre>
- Press **Continue**  
  
The demo GitLab repository used in this lab is publicly accessible and does not require authentication. Because the connector configuration still requires credentials, enter dummy values for this lab.

- Enter as **Username**  <pre>`dummy`</pre>
- Use as **Password** the pre-configured <pre>dockerhub_password</pre>
- Press **Continue**

> [!TIP] 
> Because we are using a public repository that requires no credentials, we enter dummy credentials in the connector configuration.
  
- Select **Connect through Harness Platform**
- Press **Continue**

> [!TIP] 
> The Connect to the provider dialog lets you define how Harness accesses your GitLab instance. In this lab, we use a cloud-hosted GitLab instance that Harness can reach directly from the Harness Cloud, so we select Connect through Harness Platform.
> To connect to a self-hosted GitLab instance that is not publicly reachable, select Connect through a Harness Delegate instead. In this case, Harness routes all communication with GitLab through the selected delegate, which allows you to use instances inside your own network.

- Perform the Connection Test
- Close the dialog with **Finish**

#### Step 2: Disable Policy to continue with a custom lab
> [!TIP] 
> To complete this lab, disable the governance settings you configured earlier. Your lab user has permission to modify policy settings for demonstration purposes; in a real-world environment, only a small group of authorized users can do this.

- Open the Project Settings (⚙ Icon) and select **Policies**
- Select **Policy Sets** on the top right
- Click on **our_username-policyet** 
- Click on **Edit**
- Don't do any changes on the Overview page, click on **Continue**
- Select **Warn & continue** in the "What should happen if a policy fails"
- Click on **Continue**
- Click on **Finish**

Repeat the steps for the second policy set **Workshop Pipeline Guardrails**.
- Open the policy and 
- Select **Warn & continue** in the "What should happen if a policy fails"


#### Step 3: Build the Spring Boot Sample Application from GitLab

In the next section, we create a pipeline for the GitLab repository and add evidence collection to it.

- Click on **Pipelines** in the side menu and create a new pipeline with **+ Create a Pipeline**
- Name the new pipeline <pre>`Spring-Boot-Basic from GitLab`</pre>
- Click on **Start**
- Add a **Build Stage**
- Name the stage <pre>`Build`</pre>
- Select **Third-party Git provider** as Git Provider
- In the **Connector** section your are now able to select the created GitLab connector  <pre>GitLab Demo Repo</pre>
- Finish the stage creation with **Set Up Stage**

- In the **Infrastructure** section select <pre>Cloud</pre>
- and press **Continue** at the end of the page

#### Step 4: Create Restore dependencies step

- Add a new **Run** step

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | <pre>`Restore dependencies`</pre> | |
| Command | <pre>`cd spring-boot-tutorial-basics && mvn -B dependency:go-offline`</pre>  | |

- Expand the **Optional Configuration** and add

| Input | Value | Notes |
| :--- | :--- | :--- |
| Registry Type | <pre>Third-Party Artifact Registry</pre> | |
| Container Registry | <pre>dockerhub</prep> | |
| Image | <pre>`maven:3-eclipse-temurin-25-noble`</pre> ||

- Press **Apply Changes** in the top right

#### Step 5: Create Build and Test step

- Add a new **Run** step after the Restore dependencies step

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | <pre>`Build and Test`</pre> | |
| Command | <pre>`cd spring-boot-tutorial-basics && mvn -B clean org.jacoco:jacoco-maven-plugin:0.8.14:prepare-agent verify org.jacoco:jacoco-maven-plugin:0.8.14:report`</pre>  | |

- Expand the **Optional Configuration** and add

| Input | Value | Notes |
| :--- | :--- | :--- |
| Registry Type | <pre>Third-Party Artifact Registry</pre> | |
| Container Registry | <pre>dockerhub</prep> | |
| Image | <pre>`maven:3-eclipse-temurin-25-noble`</pre> ||

- Press **Apply Changes** in the top right

#### Step 6: First Pipeline Run
- Click on **Run** to execute the pipeline. 
- Enter as Branch Name <pre>`main`</pre>
- Click on **Run Pipeline**


#### Step 7: Review and Recongiure Pipeline Run
Review the execution logs of each step. You will notice that the Restore dependencies step downloads the dependencies, and the Build and test step downloads them again. This is expected behavior because the two steps run in separate containers, and only the workspace folder `/harness` is shared between them. To make additional directories available across steps, configure Shared Paths in Harness.

- Select the **Overview** tab in the pipeline
- Under **Shared Paths** add the default dependency path <pre>`/root/.m2`</pre> 
- **Save** the pipeline
- Re-**run** the pipeline again


#### Step 8: Collect Evidences
During the pipeline run, the build tools generate information that Harness can collect. In the current run, the Policy Evaluation tab shows an overview of which policies were checked. Based on the `mvn` command, the Build and test step already produces a code coverage report and unit test results. Both can be added to Harness, so that all evidence is available in one place.

For Unit Test Results:

- Open the **Build and Test** Step
- Expand **Optional Configuration**
- Add a Reporting Path to <pre>`spring-boot-tutorial-basics/target/surefire-reports/*.xml`</pre>
- Click on **Apply Changes** on the top right

For Code Coverage Reports:

- Create a new **Run** step after "Build and Test"

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | <pre>`Coverage summary`</pre> | |
| Command | Use Code Snipped below | |

```bash
# Upload Report to Harness
cd spring-boot-tutorial-basics
hcli cov upload --file target/site/jacoco/jacoco.xml

# JaCoCo csv columns: GROUP,PACKAGE,CLASS,INSTRUCTION_MISSED,INSTRUCTION_COVERED,...
RESULT=$(awk -F, 'NR>1 {m+=$4; c+=$5} END {
  if (m+c == 0) { print "0.0 0/0"; exit }
  printf "%.1f %d/%d\n", 100*c/(m+c), c, m+c
}' target/site/jacoco/jacoco.csv)

COVERAGE_PERCENT=$(echo "$RESULT" | cut -d' ' -f1)
COVERAGE_DETAIL=$(echo "$RESULT" | cut -d' ' -f2)

export COVERAGE_PERCENT
export COVERAGE_DETAIL
echo "Instruction coverage: ${COVERAGE_PERCENT}% (${COVERAGE_DETAIL})"
```

- Expand the **Optional Configuration** and add

| Input | Value | Notes |
| :--- | :--- | :--- |
| Registry Type | <pre>Third-Party Artifact Registry</pre> | |
| Container Registry | <pre>dockerhub</prep> | |
| Image | <pre>`maven:3-eclipse-temurin-25-noble`</pre> ||

- Press **Apply Changes** in the top right
- **Save** the pipeline

> [!TIP]
> At runtime, Harness injects tools into the container. One of them is `hcli`, the Harness CLI, which you can use to interact with Harness, for example to upload files.

- Re-**run** the Pipeline
- After execution, check the **Test** and **Coverage** tab


#### Step 9: Add Code Scanner to the pipeline

- Add a new Step
- Select **Semgrep**

 Input | Value | Notes |
| :--- | :--- | :--- |
| Name | <pre>`Semgrep`</pre> | |

- Click **Apply Changes**
- **Save** the pipeline
- Re-**run** the pipeline
- Check the results in the Vulnerability tab after execution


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

In this lab, you will extend the existing `workshop` pipeline to take the artifact built in the CI/Build stage and deploy it to a Kubernetes environment using a rolling deployment strategy.

### Walkthrough

#### Step 1: Add a Deployment Stage

1. In the existing pipeline, click **Add Stage** and select **Deploy** as the stage type.
2. Enter the following values and click **Set Up Stage**.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Stage Name | <pre>`frontend`</pre> | |
| Deployment Type | Kubernetes | |

#### Step 2: Configure the Service

1. Click **+ Add Service** and configure the following values.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | <pre>`frontend`</pre> | |
| Deployment Type | Kubernetes | |
| **Add Manifest** | | |
| Manifest Type | K8s Manifest | |
| K8s Manifest Store | Code | |
| Manifest Identifier | <pre>`templates`</pre> | |
| Repository | <pre>`harness-devsecops`</pre> | |
| Branch | <pre>`main`</pre> | |
| File/Folder Path | <pre>`harness-deploy/frontend/manifests`</pre> | |
| Values.yaml | <pre>`harness-deploy/frontend/values.yaml`</pre> | |
| **Add Artifact Source** | | |
| Artifact Repository Type | Docker Registry | |
| Docker Registry Connector | dockerhub | |
| Artifact Source Identifier | <pre>`frontend`</pre> | |
| Image Path | <pre>`nikpap/harness-workshop`</pre> | |
| Tag | <pre>`<+variable.username>-<+pipeline.sequenceId>`</pre> | Select the value, click the pin, select **Expression**, and paste the value. |

2. Click **Save** to close the service window, then click **Continue**.

#### Step 3: Configure the Environment

The target infrastructure has been pre-created. The application will be deployed to a Kubernetes cluster in the given namespace.

1. Click **- Select -** in the **Specify Environment** input box.
2. Select the **prod** environment and click **Apply Selected**.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | <pre>`prod`</pre> | Make sure to select the environment and infrastructure definition. |

3. Click **- Select -** in the **Specify Infrastructure** input box.
4. From the dropdown, select **k8s**.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | <pre>`k8s`</pre> | |

5. Click **Continue**.

#### Step 4: Configure the Execution Strategy

1. Select **Rolling** and click **Use Strategy**.

The frontend is a static application, so no canary deployment is needed.

#### Step 5: Save and Run

1. Click **Save** to finalize the deployment stage.
2. Click **Run** to execute the pipeline.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Branch Name | <pre>`main`</pre> | |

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
| Stage Name | <pre>`backend`</pre> | |
| Deployment Type | Kubernetes | |

#### Step 2: Configure the Service

1. Click **- Select -** in the **Select Service** input box.
2. Select **backend**.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | <pre>`backend`</pre> | |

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
| Name | <pre>`Approval`</pre> | |
| User Groups | All Project Users | Select the project to see the **All Project Users** option. |

3. Click **Apply Changes**.

#### Step 5: Save and Run

1. Click **Save**, then click **Run**, to execute the pipeline.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Branch Name | <pre>`main`</pre> | |

2. While the canary deployment is waiting for approval, navigate to the web page and use the **Check Release** button to see if you can spot the canary.
3. From the left-hand menu, navigate to **Project Settings**.
4. Select **Project Variables**.
5. Find the application URL in the **`lab_endpoint`** variable.

<img width="1692" height="302" alt="The lab_endpoint project variable" src="https://github.com/user-attachments/assets/5a215845-eadc-479d-9c81-5185bf039243" />


#### Step 6: Replace Manual Approval with Continuous Verification

1. Edit the existing pipeline.
2. Select the **backend** stage and find the **Harness Approval** step between the Canary Deploy and Canary Destroy steps.
3. Delete the **Harness Approval** step.
4. **After** the canary deployment and **before** the canary delete step, add an **AI Verify** step with the following values.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | <pre>`Verify`</pre> | |
| Continuous Verification Type | Canary | |
| Duration | 15 min | |

5. Click **Save**, then click **Run**, to execute the pipeline.

| Input | Value | Notes |
| :--- | :--- | :--- |
| Branch Name | <pre>`main`</pre> | |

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

To use data on demand in a pipeline, for example to define a quality gate, the policy engine can evaluate it during execution. For this, the data must be available in the Output tab of an executed step, such as the COVERAGE_PERCENT output variable from the previous step.

#### Step 1: Create Policy for ondemand data (Code Coverage)

- Open the Project Settings (⚙ Icon) and select **Policies**
- Select **Policies ** on the top right
- Click **+ New Policy**
- Name the policy <pre>`Code Coverage above 70`</pre>
- Copy the following code in the policy:

```rego
package pipeline_environment

 deny[msg] {
    coverage := to_number(input.codecoverage)
    coverage < 70
    msg := sprintf("Code coverage %.2f%% is below the required minimum of 70%%", [coverage])
}
```

- To validate the policy, copy following input value in the **Testing Terminal**

```json
{ "codecoverage": 55.0 }
```
- Click on **Test**
- Click on **Save**

![](images/CodeCoverageOPATest.png)

#### Step 2: Create a second Policy to Block Critical CVEs
- Click **+ New Policy**
- Name the policy <pre>`Block Critical CVEs`</pre>
- Copy the following code in the policy:

```rego
package pipeline_environment

deny[sprintf("Pipeline can't contain any critical vulnerability '%d'", [input.criticalcount])] {  
   input.criticalcount != 0
}
```

#### Step 3: Create a Policy Sets to define the Quality Gate
- Select **Policy Sets**
- Click on **+ New Policy Set**

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name| <pre>`Quality Gate`</pre> | |
| Entity Type | <pre>Custom</pre>
| On what event should the policy set be evaluated | <pre>On Step | |

- Click on **Continue**
- Click on **Add Policy**
- Select **Block Critical CVEs** and **Code Coverage above 70**
- Ensure that **Error and exit** is selcted for both policies
- Click on **Apply**
- Click on **Finish**
- *Enable* the new Policy Set



#### Step 1: Preparing Pipeline for Quality Gates

> [!TIP]
> We contine the execeries with our `Spring-Boot-Basic from GitLab` pipeline. 

- Open the **Coverage summary** step
- Expand **Optional Configuration**
- Add the following value into the **Output Variables**: <pre>`COVERAGE_PERCENT`</pre>

- Press **Apply Changes**
- **Save** the pipeline
- Re-**run** the pipeline

#### Step 2: Access ondemand data
In the execution summary of the executed pipeline go to the **Coverage summary** step.

![](images/OutputCoverageSummary.png)

- Click on the **Copy Icon** of the Output Variabiles COVERAGE_PERCENT
- You can use the following expression to reference the result anywhere in the Harness pipeline and reuse it. The expression has this format: <pre>`<+pipeline.stages.Build.spec.execution.steps.Coverage_summary.output.outputVariables.COVERAGE_PERCENT>`</pre>

#### Step 4: Add an Quality Gate and Approval

Create a new *Stage* in your `Spring-Boot-Basic from GitLab` pipeline

- Add Stage
- Select **Approval**
- Name the stage <pre>`Quality Gate`</pre>
- Select `Harness Approval``
- Press **Set Up Stage**

- Add **before* the Approval step a *Policy* step

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | <pre>`Quality Gate`</pre> | |
| Entity Type | <pre>Custom</pre> | |
| Policy Set | <pre>Quality Gate</pre>
| Payload | Add the content below ||

```json
{
    "codecoverage": <+pipeline.stages.Build.spec.execution.steps.Coverage_summary.output.outputVariables.COVERAGE_PERCENT>,
    "criticalcount": <+pipeline.stages.Build.spec.execution.steps.Semgrep.output.outputVariables.CRITICAL>
}
```

- Press **Apply Changes**

- Open **Approval Step**
- Under Approvers > User Group select **All Project Users** (select Project)
- Switch to **Advanced Tab** of the Manual Approval Settings
- Under **Conditional Execution** select **If the previous step fails**
- Click on **Apply Changes**
- **Save** the pipeline
- Re-**run** the pipeline


> [!TIP]
> The pipeline pauses and waits for approval because the code coverage is below the required threshold, which triggers a manual approval. With code coverage above the threshold, the pipeline continues with the next steps (TBD) automatically.


[↑ Back to workshop agenda](#workshop-agenda)

---

<a id="les-8"></a>
## LES-8 — Lab 8: SBOM Generation and Enforcement

**Format:** Custom lab · **Objectives:** OBJ-5, OBJ-6

### Overview

In this lab, you will generate a Software Bill of Materials (SBOM) for application artifacts and enforce SBOM requirements in the pipeline.

### Walkthrough

> [!TIP]
> Continue the lab with your `workshop` pipeline

#### Step 1: Generate and Enforce an SBOM

- Add a new Step after the `OWASP` step into your Build stage
- Select **SBOM Orchestration**
- Configure the SBOM Orchestration with this values

| Input | Value | Notes |
| :--- | :--- | :--- |
| Name | <pre>`SBOM Orchestration`</pre> | |
| Source | <pre>Third-Party</pre> | |
| Container Registry | <pre>dockerhub</pre> | |
| Image | <pre>`nikpap/harness-workshop:<+variable.username>-<+pipeline.sequenceId>`</pre> | |
| Attest with Keyless > OIDC Provider | <pre>Harness</pre> | |

- Click on **Apply Changes**
- **Save** the Pipeline
- **Run** the Pipeline


> [!TIP]
> Once the run has finished, the Supply Chain tab shows the SBOM (Software Bill of Materials) details. As with the earlier policies, you can use this data to define additional policy gates in the pipeline.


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
