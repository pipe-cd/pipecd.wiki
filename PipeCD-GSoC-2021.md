# GSoC 2021 Project Ideas

PipeCD is a unified continuous delivery solution for multiple application kinds on multi-cloud that empowers engineers to deploy faster with more confidence.
A GitOps tool that enables doing deployment operations by a pull request on Git.

Since PipeCD is an immature project that was recently launched, there is tons of work to be done.

This page walks you through how to get started with project ideas and where to ask questions.

# Projects

- Application live state for CloudRun
- Application live state for Lambda
- Application live state for Terraform
- Drift detector for CloudRun
- Drift detector for Lambda
- Drift detector for Terraform
- Adding a CUSTOM_BIN stage
- Support deployment for AWS Cloud Formation

# Application live state for CloudRun

Difficulty: Medium

### Brief Explanation

PipeCD has the ability to visualize an application's sync state/health state with the name [Application Live State](https://pipecd.dev/docs/user-guide/application-live-state/).

Currently, it's available for only Kubernetes. We need new support that works just as well.

### Required Experience

- Go

### Preferred Experience

- Experience developing using CloudRun

### Mentors

- [@nghialv](https://github.com/nghialv)

# Application live state for Lambda

Difficulty: Medium

### Brief Explanation

PipeCD has the ability to visualize an application's sync state/health state with the name [Application Live State](https://pipecd.dev/docs/user-guide/application-live-state/).

Currently, it's available for only Kubernetes. We need new support that works just as well.

### Required Experience

- Golang

### Preferred Experience

- Experience developing using Lambda

### Mentors

- [@khanhtc1202](https://github.com/khanhtc1202)
- [@nghialv](https://github.com/nghialv)

# Application live state for Terraform

Difficulty: Hard

### Brief Explanation

PipeCD has the ability to visualize an application's sync state/health state with the name [Application Live State](https://pipecd.dev/docs/user-guide/application-live-state/).

Currently, it's available for only Kubernetes. We need new support that works just as well.

### Required Experience

- Golang

### Preferred Experience

- Experience developing using Terraform

### Mentors

- [@nghialv](https://github.com/nghialv)

# Drift detector for CloudRun

Difficulty: Medium

### Brief Explanation

PipeCD has the ability to continuously check [configuration drift](https://pipecd.dev/docs/user-guide/configuration-drift-detection/) between the current live state and the state defined at the latest commit of all applications.

Currently, it's available for only Kubernetes. We need new support that works just as well.

### Required Experience

- Golang

### Preferred Experience

- Experience developing using CloudRun

### Mentors

- [@nghialv](https://github.com/nghialv)

# Drift detector for Lambda

Difficulty: Medium

### Brief Explanation

PipeCD has the ability to continuously check [configuration drift](https://pipecd.dev/docs/user-guide/configuration-drift-detection/) between the current live state and the state defined at the latest commit of all applications.

Currently, it's available for only Kubernetes. We need new support that works just as well.

### Required Experience

- Golang

### Preferred Experience

- Experience developing using Lambda

### Mentors

- [@khanhtc1202](https://github.com/khanhtc1202)
- [@nghialv](https://github.com/nghialv)

# Drift detector for Terraform

Difficulty: Medium

### Brief Explanation

PipeCD has the ability to continuously check [configuration drift](https://pipecd.dev/docs/user-guide/configuration-drift-detection/) between the current live state and the state defined at the latest commit of all applications.

Currently, it's available for only Kubernetes. We need new support that works just as well.

### Required Experience

- Golang

### Preferred Experience

- Experience developing using Terraform

### Mentors

- [@nghialv](https://github.com/nghialv)


# Adding a CUSTOM_BIN stage

Difficulty: Hard

Issue: [https://github.com/pipe-cd/pipe/issues/1089](https://github.com/pipe-cd/pipe/issues/1089)

### Brief Explanation

PipeCD does deploy a new version of Application by executing the defined [Stages]([https://pipecd.dev/docs/concepts/#stage](https://pipecd.dev/docs/concepts/#stage)). Currently, only predefined ones can be specified and executed, but it would be nice if we have a Stage that freely runs some tasks we'd like. For example, a stage that allows users to specify a custom binary to be executed.

### Required Experience

- Golang

### Preferred Experience

- Kubernetes

### Mentors

- [@nghialv](https://github.com/nghialv)

# Support deployment for AWS Cloud Formation

Difficulty: Hard

Issue: [https://github.com/pipe-cd/pipe/issues/1527](https://github.com/pipe-cd/pipe/issues/1527)

### Brief Explanation

Currently, PipeCD is able to deploy to various kinds of Providers like Kubernetes, CloudRun, Lambda, Terraform. We're planning to add support for more providers. [Cloud Formation]([https://aws.amazon.com/jp/cloudformation/](https://aws.amazon.com/jp/cloudformation/)) is one of them.

### Required Experience

- Golang

### Preferred Experience

- AWS

### Mentors

- [@nghialv](https://github.com/nghialv)

# Team

- [@nghialv](https://github.com/nghialv)
- [@khanhtc1202](https://github.com/khanhtc1202)
- [@nakabonne](https://github.com/nakabonne)
- [@cakecatz](https://github.com/cakecatz)

# Need help?

For all questions like the application process, your pull request,... join in [CNCF slack]([https://slack.cncf.io](https://slack.cncf.io/)) workspace and head over to [#pipecd]([https://app.slack.com/client/T08PSQ7BQ/C01B27F9T0X](https://app.slack.com/client/T08PSQ7BQ/C01B27F9T0X)) channel.
