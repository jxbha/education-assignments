# Getting Started with Terraform

Terraform is the most popular language for defining and provisioning Infrastructure as Code (IaC).

In this guide, you will use Terraform to provision a docker container running an nginx web server on your local system. This will cover:

- Various Terraform concepts: providers, block types, arguments
- Creating infrastructure resources using Terraform
- Validating functionality of Terraform-provisioned infrastructure
- Deleting Terraform-state-managed resources

## Prerequisites

- [Docker](https://docs.docker.com/)
- [cURL](https://curl.se/)

## Installing Terraform

To install Terraform, visit [Hashicorp's developer site](https://developer.hashicorp.com/terraform/install) and follow the installation instructions for your intended system; this will either be directly downloading the binary or adding it via package manager.

When complete, confirm you have it installed with a `terraform -version`

```shell
$ terraform -version
Terraform v1.14.5
on linux_amd64
+ provider registry.terraform.io/kreuzwerker/docker v3.6.2

Your version of Terraform is out of date! The latest version
is 1.14.6. You can update by downloading from https://developer.hashicorp.com/terraform/install
```

## Preparing The Environment

With Terraform installed, let's create some infrastructure.

When first working with Terraform, we recommend creating a new directory on your system specifically for your Terraform project. This keeps things clean and organized.

```shell
$ mkdir terraform-demo
$ cd terraform-demo
```

Next, create a file for your Terraform configuration, written in [Hashicorp Configuration Language (HCL)](https://developer.hashicorp.com/terraform/language/syntax/configuration). The standard convention is to name your Terraform entrypoint "main.tf".

```shell
$ touch main.tf
```


## Writing The Terraform Configuration

Paste the following configuration into the file (if manually copying the Terraform and not in a terminal, copy between the EOF lines).

```shell
$ cat <<EOF > main.tf
terraform {
  required_providers {
    docker = {
      source = "kreuzwerker/docker"
    }
  }
}
provider "docker" {
    host = "unix:///var/run/docker.sock"
}
resource "docker_container" "nginx" {
  image = docker_image.nginx.name
  name  = "training"
  ports {
    internal = 80
    external = 80
  }
}
resource "docker_image" "nginx" {
  name = "nginx:latest"
}
EOF
```

Let's walk through the HCL briefly.

```hcl
terraform {
  required_providers {
    docker = {
      source = "kreuzwerker/docker"
    }
  }
}
```

The `required_providers` block dictates what source API will be imported from Terraform's provider registry. In this case, you are choosing [kreuzwerker/docker](https://registry.terraform.io/providers/kreuzwerker/docker/latest).

```hcl
provider "docker" {
    host = "unix:///var/run/docker.sock"
}
```

The `provider` block sets any specific configuration options for that provider. Here, you are establishing the socket for the host to use when calling Docker.

```hcl
resource "docker_container" "nginx" {
  image = docker_image.nginx.name
  name  = "training"
  ports {
    internal = 80
    external = 80
  }
}
```

A `resource` block declares a resource defined by the Terraform provider - such as `"docker_container"` - with a user-defined label for that resource (`"nginx"`). Within the block, arguments can be configured to customize the resource. In this case, the values for image, name, and exposed ports are all defined by you. Available arguments can be found in the relevant provider's documentation (such as the [docker provider](https://registry.terraform.io/providers/kreuzwerker/docker/latest/docs/resources/container)).

```hcl
resource "docker_image" "nginx" {
  name = "nginx:latest"
}
```

This resource block defines a `docker_image` to be used with the `docker_container` resource. We recommend distinguishing arguments with potential variability from provisioned resources when possible, for maintainability.

## Executing the Terraform

Initialize Terraform with the `init` command. The `docker` provider will be installed from Terraform's registry.

```shell
$ terraform init
Initializing the backend...
Initializing provider plugins...
- Finding latest version of kreuzwerker/docker...
- Installing kreuzwerker/docker v3.6.2...
- Installed kreuzwerker/docker v3.6.2 (self-signed, key ID BD080C4571C6104C)
Partner and community providers are signed by their developers.
If you'd like to know more about provider signing, you can read about it here:
https://developer.hashicorp.com/terraform/cli/plugins/signing
Terraform has created a lock file .terraform.lock.hcl to record the provider
selections it made above. Include this file in your version control repository
so that Terraform can guarantee to make the same selections by default when
you run "terraform init" in the future.

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.
```

> Note: You should now see a `.terraform/` directory in your working directory; this is where terraform saves information about any defined providers.

If it ran successfully, plan the resource creation. We recommend you output your plan to a file to minimize drift between the plan and provision time.

Review the proposed configuration.

```shell
$ terraform plan -out "default.tfplan"

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  # docker_container.nginx will be created
  + resource "docker_container" "nginx" {
      + attach                                      = false
      + bridge                                      = (known after apply)
      + command                                     = (known after apply)
      + container_logs                              = (known after apply)
      + container_read_refresh_timeout_milliseconds = 15000
      + entrypoint                                  = (known after apply)
      + env                                         = (known after apply)
      + exit_code                                   = (known after apply)
      + hostname                                    = (known after apply)
      + id                                          = (known after apply)
      + image                                       = "nginx:latest"
      + init                                        = (known after apply)
      + ipc_mode                                    = (known after apply)
      + log_driver                                  = (known after apply)
      + logs                                        = false
      + must_run                                    = true
      + name                                        = "training"
      + network_data                                = (known after apply)
      + network_mode                                = "bridge"
      + read_only                                   = false
      + remove_volumes                              = true
      + restart                                     = "no"
      + rm                                          = false
      + runtime                                     = (known after apply)
      + security_opts                               = (known after apply)
      + shm_size                                    = (known after apply)
      + start                                       = true
      + stdin_open                                  = false
      + stop_signal                                 = (known after apply)
      + stop_timeout                                = (known after apply)
      + tty                                         = false
      + wait                                        = false
      + wait_timeout                                = 60

      + healthcheck (known after apply)

      + labels (known after apply)

      + ports {
          + external = 80
          + internal = 80
          + ip       = "0.0.0.0"
          + protocol = "tcp"
        }
    }

  # docker_image.nginx will be created
  + resource "docker_image" "nginx" {
      + id          = (known after apply)
      + image_id    = (known after apply)
      + name        = "nginx:latest"
      + repo_digest = (known after apply)
    }

Plan: 2 to add, 0 to change, 0 to destroy.

──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

Saved the plan to: default.tfplan

To perform exactly these actions, run the following command to apply:
    terraform apply "default.tfplan"

```

Review the changes. If satisfied, apply the plan.

```shell
$ terraform apply "default.tfplan"
docker_image.nginx: Creating...
docker_image.nginx: Creation complete after 4s [id=sha256:fd204fe2f75024354b1f979d38cc43def9e049cc2df1cda45074d1b84c4f9b3enginx:latest]
docker_container.nginx: Creating...
docker_container.nginx: Creation complete after 0s [id=1243717118bd6203052c96a87e4abdd4878db8648113bf16744a34f5313dd33c]

Apply complete! Resources: 2 added, 0 changed, 0 destroyed.
```

The command may take up to a few minutes to run and will display a message indicating that the resource was created.

We can review our state with `terraform show`.

```shell
$ terraform show
# docker_container.nginx:
resource "docker_container" "nginx" {
    attach                                      = false
    bridge                                      = null
    command                                     = [
        "nginx",
        "-g",
        "daemon off;",
    ]
    container_read_refresh_timeout_milliseconds = 15000
    cpu_set                                     = null
    cpu_shares                                  = 0
    domainname                                  = null
    entrypoint                                  = [
        "/docker-entrypoint.sh",
    ]
    env                                         = []
    hostname                                    = "1243717118bd"
    id                                          = "1243717118bd6203052c96a87e4abdd4878db8648113bf16744a34f5313dd33c"
    image                                       = "nginx:latest"
    init                                        = false
    ipc_mode                                    = "private"
    log_driver                                  = "json-file"
    logs                                        = false
    max_retry_count                             = 0
    memory                                      = 0
    memory_swap                                 = 0
    must_run                                    = true
    name                                        = "training"
    network_data                                = [
        {
            gateway                   = "172.17.0.1"
            global_ipv6_address       = null
            global_ipv6_prefix_length = 0
            ip_address                = "172.17.0.2"
            ip_prefix_length          = 16
            ipv6_gateway              = null
            mac_address               = "02:42:ac:11:00:02"
            network_name              = "bridge"
        },
    ]
    network_mode                                = "bridge"
    pid_mode                                    = null
    privileged                                  = false
    publish_all_ports                           = false
    read_only                                   = false
    remove_volumes                              = true
    restart                                     = "no"
    rm                                          = false
    runtime                                     = "runc"
    security_opts                               = []
    shm_size                                    = 64
    start                                       = true
    stdin_open                                  = false
    stop_signal                                 = "SIGQUIT"
    stop_timeout                                = 0
    tty                                         = false
    user                                        = null
    userns_mode                                 = null
    wait                                        = false
    wait_timeout                                = 60
    working_dir                                 = null

    ports {
        external = 80
        internal = 80
        ip       = "0.0.0.0"
        protocol = "tcp"
    }
}

# docker_image.nginx:
resource "docker_image" "nginx" {
    id          = "sha256:fd204fe2f75024354b1f979d38cc43def9e049cc2df1cda45074d1b84c4f9b3enginx:latest"
    image_id    = "sha256:fd204fe2f75024354b1f979d38cc43def9e049cc2df1cda45074d1b84c4f9b3e"
    name        = "nginx:latest"
    repo_digest = "nginx@sha256:0236ee02dcbce00b9bd83e0f5fbc51069e7e1161bd59d99885b3ae1734f3392e"
}
```

>Note: You should now see a `terraform.tfstate` file in your working directory. This is the source of truth for the Terraform-managed resources in this project. **Be wary of manual edits to this file.**

## Validating the resource

Make sure the server is up. Curl localhost to confirm.

```shell
$ curl localhost:80
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```

If you see nginx output, you have provisioned an nginx docker container using Terraform!

Finally, clean up the resources. As this is a destructive action, Terraform will prompt you for confirmation before continuing. Review your changes, and accept the execution plan by typing `yes` followed by ENTER.

```shell
$ terraform destroy
docker_image.nginx: Refreshing state... [id=sha256:fd204fe2f75024354b1f979d38cc43def9e049cc2df1cda45074d1b84c4f9b3enginx:latest]
docker_container.nginx: Refreshing state... [id=1243717118bd6203052c96a87e4abdd4878db8648113bf16744a34f5313dd33c]

Terraform used the selected providers to generate the following execution plan. Resource actions are indicated with the following symbols:
  - destroy

Terraform will perform the following actions:

  # docker_container.nginx will be destroyed
  - resource "docker_container" "nginx" {
      - attach                                      = false -> null
      - command                                     = [
          - "nginx",
          - "-g",
          - "daemon off;",
        ] -> null
      - container_read_refresh_timeout_milliseconds = 15000 -> null
      - cpu_shares                                  = 0 -> null
      - dns                                         = [] -> null
      - dns_opts                                    = [] -> null
      - dns_search                                  = [] -> null
      - entrypoint                                  = [
          - "/docker-entrypoint.sh",
        ] -> null
      - env                                         = [] -> null
      - group_add                                   = [] -> null
      - hostname                                    = "1243717118bd" -> null
      - id                                          = "1243717118bd6203052c96a87e4abdd4878db8648113bf16744a34f5313dd33c" -> null
      - image                                       = "nginx:latest" -> null
      - init                                        = false -> null
      - ipc_mode                                    = "private" -> null
      - log_driver                                  = "json-file" -> null
      - log_opts                                    = {} -> null
      - logs                                        = false -> null
      - max_retry_count                             = 0 -> null
      - memory                                      = 0 -> null
      - memory_swap                                 = 0 -> null
      - must_run                                    = true -> null
      - name                                        = "training" -> null
      - network_data                                = [
          - {
              - gateway                   = "172.17.0.1"
              - global_ipv6_prefix_length = 0
              - ip_address                = "172.17.0.2"
              - ip_prefix_length          = 16
              - mac_address               = "02:42:ac:11:00:02"
              - network_name              = "bridge"
                # (2 unchanged attributes hidden)
            },
        ] -> null
      - network_mode                                = "bridge" -> null
      - privileged                                  = false -> null
      - publish_all_ports                           = false -> null
      - read_only                                   = false -> null
      - remove_volumes                              = true -> null
      - restart                                     = "no" -> null
      - rm                                          = false -> null
      - runtime                                     = "runc" -> null
      - security_opts                               = [] -> null
      - shm_size                                    = 64 -> null
      - start                                       = true -> null
      - stdin_open                                  = false -> null
      - stop_signal                                 = "SIGQUIT" -> null
      - stop_timeout                                = 0 -> null
      - storage_opts                                = {} -> null
      - sysctls                                     = {} -> null
      - tmpfs                                       = {} -> null
      - tty                                         = false -> null
      - wait                                        = false -> null
      - wait_timeout                                = 60 -> null
        # (7 unchanged attributes hidden)

      - ports {
          - external = 80 -> null
          - internal = 80 -> null
          - ip       = "0.0.0.0" -> null
          - protocol = "tcp" -> null
        }
    }

  # docker_image.nginx will be destroyed
  - resource "docker_image" "nginx" {
      - id          = "sha256:fd204fe2f75024354b1f979d38cc43def9e049cc2df1cda45074d1b84c4f9b3enginx:latest" -> null
      - image_id    = "sha256:fd204fe2f75024354b1f979d38cc43def9e049cc2df1cda45074d1b84c4f9b3e" -> null
      - name        = "nginx:latest" -> null
      - repo_digest = "nginx@sha256:0236ee02dcbce00b9bd83e0f5fbc51069e7e1161bd59d99885b3ae1734f3392e" -> null
    }

Plan: 0 to add, 0 to change, 2 to destroy.

Do you really want to destroy all resources?
  Terraform will destroy all your managed infrastructure, as shown above.
  There is no undo. Only 'yes' will be accepted to confirm.

    Enter a value: yes

docker_container.nginx: Destroying... [id=1243717118bd6203052c96a87e4abdd4878db8648113bf16744a34f5313dd33c]
docker_container.nginx: Destruction complete after 0s
docker_image.nginx: Destroying... [id=sha256:fd204fe2f75024354b1f979d38cc43def9e049cc2df1cda45074d1b84c4f9b3enginx:latest]
docker_image.nginx: Destruction complete after 0s

Destroy complete! Resources: 2 destroyed.
```

## Next Steps

In this guide, you used Terraform to deploy infrastructure in the form of an nginx docker container. You tested your work by ensuring the nginx web server was running, and then cleaned up the environment when done. You learned about Hashicorp Configuration Language and how Terraform uses it to define providers, resources, and arguments.

For next steps, add additional containers, try a different provider, or build something else! Visit [Terraform's main page](https://developer.hashicorp.com/terraform) for documentation, use cases, and more tutorials.

All code provided in this guide can be found at the author's [GitHub](https://www.github.com/jxbha/education-assignments). If you find any error with the above examples, please open a GitHub Issue there!
