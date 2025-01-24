# Configuration Guide

This page explains the structure and details of the configuration file used for defining pipelines in your system.

## Overview
The configuration file allows you to define pipelines, each composed of a series of steps. Each step specifies the actions to perform, including contacting servers, sending payloads, and the method of communication.

### File Structure
The configuration file is written in YAML format.

Below is the general structure:

```yaml
pipelines:
    - name: "<pipeline_name>"
      steps:
          - name: "<step_name>"
            hostname: "<server_address>"
            contactURL: "<endpoint_path>"
            method: "<http_method>"
            payload: <payload_data>
```

## Definitions

### Pipelines
- **name**: The name of the pipeline. This should uniquely identify the pipeline.

### Steps
Each step represents an action to perform within the pipeline. Steps are executed sequentially in the order they appear.

- **name**: The name of the step. This should uniquely identify the step within the pipeline.
- **hostname**: The address of the server to contact. This can be an IP address, a hostname, or a domain with an optional port number (e.g., `localhost:8001`).
- **contactURL**: The endpoint path for the action. This can include templating variables (e.g., `http://{hostname}/job/{job_id}`).
- **method**: The HTTP method to use when contacting the server. Supported methods are:
  - `get`
  - `post`
- **payload**: The data to send with the request. This can be any string. In cases where templating is used, variables are substituted dynamically.

### Templating
The payload and `contactURL` support templating using available variables. These variables are defined dynamically and substituted during execution. The currently supported variables are:

- `job_id`: A unique identifier (automatically incremented) for the job.
- `hostname`: The hostname of the server.
- `download_url`: The url given by the previous step

> All these variables are accessible as `{var_name}`

#### Example Payload with Templating
```yaml
payload:
    dataDestination: "https://this/can/be/a/template/{job_id}"
contactURL: "http://{hostname}/job/{job_id}"
```

## Example Configurations

### Example 1: Configuration Template
```yaml
pipelines:
    - name: "pipeline"
      steps:
          - name: "Step1"
            hostname: "Server1"
            contactURL: "http://{hostname}/job/{job_id}"
            method: "post"
            payload:
                dataSource: "https://ExternalServer/download/{job_id}.yaml"
          - name: "Step2"
            hostname: "Server2:8000"
            contactURL: "http://{hostname}/job/{job_id}"
            method: "post"
            payload:
                dataSource: "https://ExternalServer/download/{job_id}.json"
```

## Notes
1. The payload can be any valid string and is optional.
2. Use `{job_id}` and `{hostname}` in the payload and `contactURL` for dynamic substitution.
3. Ensure that the hostname and contactURL are correctly configured for the target server.
4. WARNING: The orchestrator must receive a "dataSource" in the response to start the process

This guide should help you set up and manage your pipeline configurations effectively.

